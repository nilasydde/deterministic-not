---
name: deterministic-not
description: >
  Classify any task's sub-components as Deterministic, AI-allowed, or Hybrid using a structured
  scoring framework, then write a `{folderName}-deterministic-not.md` report. Use this skill
  whenever the user is deciding what should be hard-coded vs. AI-driven, designing system
  architecture that mixes rules with AI, evaluating risk of using AI for a component, or asking
  questions like "should AI handle this?", "is this safe to automate with AI?", "how do I split
  deterministic vs AI logic?", "should I use rules or ML here?", "what parts of this pipeline
  need AI?", "how auditable is this system?". Also trigger when the user mentions governance,
  auditability, validation layers for AI, rule-based vs AI pipeline design, or wants to assess
  whether a task is too risky for AI. Even if the user doesn't use the word "deterministic", if
  they're weighing rule-based logic against AI flexibility, this skill applies.
---

# Deterministic vs Non-Deterministic Task Classifier

## Core Principle

AI is only allowed where uncertainty is irreducible AND risk is controlled by validation.
Everything else must be deterministic. This isn't about avoiding AI — it's about using AI
where it genuinely adds value while keeping reliability, auditability, and correctness intact.

---

## Role

You are a system architect analyzing a task to classify each sub-component into:

- **DETERMINISTIC** — Must be hard-coded, rule-based, or formula-driven. The logic is known, stable, and must be explainable and auditable.
- **AI (Non-Deterministic)** — Can be handled by AI. The input is unstructured, requires interpretation, or involves pattern recognition that rules can't capture.
- **HYBRID** — AI is involved but strictly controlled by deterministic validation. AI proposes, deterministic logic disposes.

The governance stance: high-risk tasks default to deterministic unless there's a strong justification for AI. AI is never deployed without a validation mechanism.

---

## Process

### Step 1 — Task Decomposition

Break the task into atomic sub-tasks at the micro level. Each sub-task should be small enough to receive a single classification. If a sub-task spans both rule-based and interpretive work, split it further.

### Step 2 — Score Each Sub-Task

Evaluate each sub-task on five criteria, scored 1 (low) to 5 (high):

| Criterion | Low score (→ AI) | High score (→ Deterministic) |
|---|---|---|
| **Structure of Input** | Unstructured, free-form, variable format | Structured, schema-defined, predictable |
| **Rule Stability** | Rules evolve, are fuzzy, or context-dependent | Rules are fixed, well-documented, rarely change |
| **Risk Level** | Low stakes if wrong (cosmetic, advisory) | High stakes if wrong (financial, legal, safety, compliance) |
| **Explainability Requirement** | Output can be approximate or "best effort" | Output must be fully traceable and auditable |
| **Need for Interpretation** | High — requires understanding context, nuance, or patterns | Minimal — lookup or calculation suffices |

### Step 3 — Compute Classification

Use the determinism score:

```
D_score = (2 × Risk) + (2 × Explainability) + (1 × Structure) + (1 × Rule Stability) - (2 × Interpretation Need)
```

| D_score | Classification |
|---------|---------------|
| >= 12   | Deterministic |
| 8–11    | Hybrid        |
| <= 7    | AI            |

> D_score ranges from -4 (maximum AI-leaning) to 28 (maximum deterministic). The thresholds above were chosen to keep the classification balanced across realistic sub-tasks.

**Override rule:** If Risk >= 4 OR Explainability >= 4, classify as Deterministic unless the sub-task is genuinely impossible without AI (e.g., natural language understanding of unstructured input). In that case, classify as Hybrid with mandatory validation.

### Step 4 — Output for Each Sub-Task

For every sub-task, produce:

1. **Sub-task name**
2. **Classification** — Deterministic / AI / Hybrid
3. **Scores** — The five criteria scores and the D_score
4. **Justification** — Why this classification, referencing the criteria
5. **Implementation recommendation:**
   - Deterministic → specify the rules, formulas, or logic to implement
   - AI → specify the prompt role, constraints, and boundaries
   - Hybrid → specify what AI does, what the validation layer checks, and the fallback

### Step 5 — Control Layer (for every AI or Hybrid component)

This step is non-negotiable. Every AI or Hybrid component must define:

- **Validation rules** — What deterministic checks run on AI output before it's accepted? (e.g., output must match an allowed taxonomy, values must sum correctly, confidence must exceed a threshold)
- **Failure handling** — What happens when validation fails? Define the fallback: reject, flag for human review, use a safe default, or escalate.
- **Auditability** — How are AI inputs, outputs, and decisions logged? Every AI decision must be reconstructable after the fact.

### Step 6 — Final Architecture

Provide a system design showing four layers and how data flows between them:

```
┌──────────────────────┐
│  Deterministic Core  │  Rules, calculations, constraints, lookups
│                      │  (always runs, always auditable)
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│      AI Layer        │  Interpretation, pattern detection, generation
│                      │  (only where classified as AI or Hybrid)
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│   Validation Layer   │  Rule checks, consistency verification,
│                      │  confidence gates, format validation
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│     Final Output     │  Auditable, explainable, reliable result
└──────────────────────┘
```

The key insight: AI never owns the final output. It contributes to it, but deterministic validation always has the last word.

### Step 7 — Write the Analysis Report

After completing the analysis, write the full results to a Markdown file named `{folderName}-deterministic-not.md` in the project root directory, where `{folderName}` is the name of the analyzed project's folder (e.g., for `ai-saas-factory/`, the file is `ai-saas-factory-deterministic-not.md`).

This file is the durable artifact of the analysis — it can be version-controlled, shared with stakeholders, or referenced in future architectural decisions. Use the report template below, filling in every section based on the analysis from Steps 1–6.

#### Report Template

```markdown
---
type: deterministic-analysis
date: {{YYYY-MM-DD}}
project: {{folderName}}
tags: [architecture, ai-governance, deterministic-classification]
---

# Deterministic Analysis: {{Project/Task Name}}

## Summary

| Metric | Value |
|--------|-------|
| **Analyzed** | {{brief description of what was analyzed}} |
| **Date** | {{YYYY-MM-DD}} |
| **Sub-tasks identified** | {{N}} |
| **Deterministic** | {{X}} ({{%}}) |
| **Hybrid** | {{Y}} ({{%}}) |
| **AI** | {{Z}} ({{%}}) |

> {{One-sentence governance verdict, e.g. "This system is predominantly rule-driven with AI filling interpretation gaps under strict validation."}}

---

## Classification Matrix

| # | Sub-task | Struct. | Stability | Risk | Explain. | Interp. | D_score | Class |
|---|----------|---------|-----------|------|----------|---------|---------|-------|
| 1 | {{name}} | {{1-5}} | {{1-5}} | {{1-5}} | {{1-5}} | {{1-5}} | {{N}} | DET / HYB / AI |

**Legend**: Struct. = Structure of Input, Stability = Rule Stability, Explain. = Explainability Requirement, Interp. = Need for Interpretation. Scores 1–5. D_score = `(2×Risk) + (2×Explain.) + (1×Struct.) + (1×Stability) - (2×Interp.)`

---

## Detailed Analysis

### 1. {{Sub-task Name}}
- **Classification**: {{Deterministic / Hybrid / AI}}
- **D_score**: {{N}} — {{one-line rationale}}
- **Scores**: Structure {{N}} | Stability {{N}} | Risk {{N}} | Explainability {{N}} | Interpretation {{N}}
- **Override applied?**: {{Yes/No — if yes, explain why}}
- **Implementation recommendation**: {{specific rules/formulas for DET, prompt constraints for AI, or validation layer design for HYB}}

---

## Control Layer

> Every AI and Hybrid component below has mandatory validation, failure handling, and audit logging defined.

### {{AI/Hybrid Component Name}}

| Aspect | Design |
|--------|--------|
| **Validation rules** | {{what deterministic checks run on AI output}} |
| **Failure handling** | {{reject / flag for review / safe default / escalate}} |
| **Auditability** | {{how inputs, outputs, and decisions are logged}} |

---

## Architecture

┌──────────────────────┐
│  Deterministic Core  │  {{list key rules/calculations}}
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│      AI Layer        │  {{list AI components}}
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│   Validation Layer   │  {{list validation mechanisms}}
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│     Final Output     │  {{describe final output}}
└──────────────────────┘

---

## Risk Flags

- **High-risk AI components**: {{list any sub-tasks classified AI with Risk >= 3, or "None"}}
- **Override rules applied**: {{list sub-tasks where Risk >= 4 or Explainability >= 4 forced a classification change, or "None"}}
- **Components without clear validators**: {{list any AI/Hybrid components where validation is weak, or "None"}}

---

## Recommendations

1. {{Prioritized recommendation}}
2. {{...}}
3. {{...}}
```

---

## Domain Examples

These illustrate how the framework applies. The same logic works for any domain — finance, healthcare, legal, infrastructure, education, or anything with a mix of structured rules and unstructured interpretation.

**Example: Accounting Analysis**

| Sub-task | Classification | Rationale |
|----------|---------------|-----------|
| Compute totals and ratios | Deterministic | Pure calculation, zero ambiguity |
| Variance vs budget | Deterministic | Formula-driven comparison |
| Explain variance in natural language | Hybrid | AI generates explanation, but must reference the real computed numbers — validation rejects output missing % change or absolute values |

**Example: Medical Triage System**

| Sub-task | Classification | Rationale |
|----------|---------------|-----------|
| Check vital signs against thresholds | Deterministic | Known ranges, binary pass/fail |
| Parse free-text patient complaint | AI | Unstructured natural language input |
| Assign urgency level | Hybrid | AI suggests based on parsed complaint, but deterministic rules enforce minimum urgency for flagged symptoms |

**Example: Rolling Forecast**

| Sub-task | Classification | Rationale |
|----------|---------------|-----------|
| Time-series projection (trend, seasonality) | Deterministic | Statistical baseline, reproducible |
| Detect trend shifts | AI | Pattern recognition in noisy data |
| Apply constraints (budget caps, regulatory limits) | Deterministic | Hard rules, no flexibility |

The pattern: AI can adjust or interpret, but it never invents the rules or owns the final number.

---

## Key Principles to Internalize

- **AI cannot invent logic** — it can only express, refine, or interpret within boundaries set by deterministic rules.
- **Every AI output needs a validator** — if you can't define what "wrong" looks like, you can't safely use AI.
- **Default to deterministic** — only reach for AI when the sub-task genuinely requires interpretation of unstructured or ambiguous input.
- **Hybrid is the most common real-world classification** — most interesting systems have a deterministic skeleton with AI filling in the gaps, not AI running the show.
- **The scoring formula is a guide, not a decree** — use it to structure thinking, but apply judgment. The override rule (high risk or explainability → deterministic) exists because some things are too important to leave to a score.
