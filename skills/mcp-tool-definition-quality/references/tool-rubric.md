# Per-tool rubric (TDQS)

A paraphrase of the per-tool scoring in Glama's TDQS spec: <https://github.com/glama-ai/tool-definition-quality-score>. For exact wording, the prompts, and the calibration examples, read the spec. Points the spec leaves open are marked **Unspecified**.

## How a tool is scored

1. **Signals.** Deterministic facts computed first: parameter count, required count, schema description coverage, enum count, whether there are nested objects.
2. **Gates.** Applied before or after the LLM (see below).
3. **LLM judgment.** One call per tool scores the six dimensions 1–5, each with a short justification, and says whether the description contradicts the annotations.
4. **Post-processing.** Caps and flags are applied. Any dimension below 3 is recorded as a *smell*.

**Schema coverage** = the share of input properties with a non-empty description, rounded. A tool with no parameters has 100% coverage.

## The six dimensions

### Purpose Clarity (25%)
Does the description say what the tool does?
- 5: specific verb and resource, and tells the tool apart from its siblings
- 4: clear, but doesn't tell it apart from siblings
- 3: vague
- 2: tautology, restating the name or title
- 1: missing or misleading

### Usage Guidelines (20%)
Does it say when to use this tool rather than an alternative?
- 5: says when, when not, and names the alternatives
- 4: clear context, no exclusions
- 3: usage only implied
- 2: no guidance
- 1: misleading guidance

### Behavioral Transparency (20%)
Does it disclose behavior beyond what the annotations declare?
- With annotations present, the bar is lower. Credit goes to what annotations can't express: what gets destroyed, auth needs, rate limits, scope.
- With no annotations, the description carries the whole burden. A mutating tool with no annotations and no mention of side effects or permissions scores about 2.
- A contradiction with the annotations scores 1, always.
- **Unspecified:** the spec gives no full 1–5 ladder for this dimension, only these cases.

### Parameter Semantics (15%)
Does the description add meaning beyond the input schema?
- Zero parameters: baseline 4.
- Coverage above 80%: baseline 3, even if the description says nothing about parameters, because the schema is doing the work.
- Coverage below 50%: the description has to make up the gap.
- **Unspecified:** no stated baseline for coverage between 50% and 80%.

### Conciseness & Structure (10%)
Is the description an appropriate size, with key information first and no wasted sentences? Being under-specified is not the same as being concise: a one-word description scores low here.

### Contextual Completeness (10%)
Is the description complete given the tool's complexity and what its structured fields already cover?
- An output schema with described fields means the description needn't explain return values. A bare `{"type": "object"}` covers nothing. The credit comes from documented fields, not from having a schema.
- Complexity is judged from the signals: parameter and required counts, coverage, enums, nesting.

## Gates and flags

| Condition | Effect | Flag |
|---|---|---|
| Description empty or only whitespace | No LLM call. Every dimension 1, TDQS 1.0. | No Description |
| Description, lowercased and trimmed, equals the tool name or title | Purpose Clarity capped at 2 after the LLM runs | Tautological Description |
| LLM finds the description contradicts the annotations | Behavioral Transparency set to 1 | Annotation Contradiction |

Flags are separate from smells. A flag changes the score only through the dimension effect shown in the table.

## Arithmetic

```
TDQS = 0.25·Purpose + 0.20·Usage + 0.20·Behavior
     + 0.15·Parameters + 0.10·Conciseness + 0.10·Completeness
```

The result is rounded half-up to one decimal. The spec does this with integer arithmetic to avoid floating-point drift, which matters only when matching official scores exactly.

## Tiers

| Tier | Score |
|---|---|
| A | ≥ 3.5 |
| B | ≥ 3.0 (passing) |
| C | ≥ 2.0 |
| D | ≥ 1.0 |
| F | < 1.0 |

## Where real tools fall short

From the spec's corpus statistics as of June 2026: across roughly 228k tools, the weakest dimensions were Behavioral Transparency and Usage Guidelines, each scoring below 3 for nearly half of all tools. When time is short, check those two first.
