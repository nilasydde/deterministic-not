# deterministic-not

A Claude Code plugin that classifies any task's sub-components as **Deterministic**, **AI-allowed**, or **Hybrid** using a structured scoring framework — then generates a durable `.md` analysis report.

## Why

Most systems don't need AI everywhere. This plugin helps you decide *where* AI genuinely adds value and where hard-coded rules are safer, cheaper, and more auditable. It applies a weighted scoring formula across five criteria (risk, explainability, input structure, rule stability, interpretation need) and produces a classification with implementation recommendations.

## What it does

1. **Decomposes** your task into atomic sub-tasks
2. **Scores** each sub-task on 5 weighted criteria (1-5 scale)
3. **Classifies** each as Deterministic, Hybrid, or AI using a formula
4. **Defines control layers** for every AI/Hybrid component (validation, failure handling, auditability)
5. **Generates a 4-layer architecture** diagram
6. **Writes a report** to `{folderName}-deterministic-not.md` in your project root

## Install

```bash
claude plugin add nilasydde/deterministic-not
```

## Usage

Just ask Claude questions like:

- "Should AI handle this, or should I hard-code it?"
- "What parts of this pipeline need AI?"
- "How do I split deterministic vs AI logic?"
- "Is this safe to automate with AI?"
- "How auditable is this system?"
- "Should I use rules or ML here?"

The skill triggers automatically when you're weighing rule-based logic against AI flexibility.

## Output

The plugin generates a `{folderName}-deterministic-not.md` report containing:

| Section | Content |
|---------|---------|
| **Summary** | Classification breakdown with percentages and governance verdict |
| **Classification Matrix** | Full scoring table for all sub-tasks |
| **Detailed Analysis** | Per-sub-task scores, rationale, overrides, and implementation recommendations |
| **Control Layer** | Validation rules, failure handling, and auditability for every AI/Hybrid component |
| **Architecture** | 4-layer diagram (Deterministic Core > AI Layer > Validation > Final Output) |
| **Risk Flags** | High-risk AI components, override rules applied, weak validators |
| **Recommendations** | Prioritized next steps |

## Scoring Formula

```
D_score = (2 x Risk) + (2 x Explainability) + (1 x Structure) + (1 x Rule Stability) - (2 x Interpretation Need)
```

| D_score | Classification |
|---------|---------------|
| >= 12   | Deterministic |
| 8-11    | Hybrid        |
| <= 7    | AI            |

Override: If Risk >= 4 OR Explainability >= 4, the sub-task defaults to Deterministic unless AI is genuinely required (then Hybrid with mandatory validation).

## Examples

The framework works across any domain:

- **Accounting**: Compute totals (Deterministic) vs. explain variance in natural language (Hybrid)
- **Medical triage**: Vital signs against thresholds (Deterministic) vs. parse free-text complaint (AI)
- **Forecasting**: Time-series projection (Deterministic) vs. detect trend shifts (AI)

## License

MIT
