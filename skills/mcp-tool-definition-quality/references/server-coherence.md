# Server-level rubric (TDQS)

A paraphrase of the server-level scoring in Glama's TDQS spec: <https://github.com/glama-ai/tool-definition-quality-score>. For exact wording, read the spec. Points the spec leaves open are marked **Unspecified**.

## Server score

```
description_quality = round1(0.6 · mean(tool TDQS) + 0.4 · min(tool TDQS))
coherence           = round1(mean of the four coherence dimensions)
overall             = round1(0.7 · description_quality + 0.3 · coherence)
```

- `description_quality` is computed only once at least 80% of the server's tools are scored.
- The `min` term means **one weak tool pulls the whole server down.** Fixing the worst tool usually helps more than polishing the best.
- Tiers are the same as per tool (see [tool-rubric.md](tool-rubric.md)).

## Coherence dimensions (each 1–5, equal weight)

### Disambiguation
Can an agent tell the tools apart?
- 5: every tool has a distinct purpose
- 4: mostly distinct; one or two could be confused
- 3: some overlap, but the descriptions help
- 2: several tools with unclear boundaries
- 1: several tools seem to do the same thing

This is scored on purpose overlap alone. Shadowing is reported separately and does not lower it.

### Naming Consistency
Do names follow a predictable pattern? Consistency matters more than which convention you use: all camelCase is fine, mixing styles is not.
- 5: a consistent verb_noun pattern throughout
- 4: minor deviations
- 3: mixed conventions, still readable
- 2: mixed styles or inconsistent verbs
- 1: no discernible pattern

If another skill or the organization sets a naming convention, follow it. This dimension rewards consistency, not one particular style.

### Tool Count Appropriateness
Is the number of tools right for the server's scope?
- 5: each tool earns its place, typically 3–15 tools
- 4: slightly more or fewer than that, but reasonable
- 3: borderline: 1–2 tools feels thin, or 16–25 feels heavy
- 2 and 1: too many or too few
- **Unspecified:** the spec isn't consistent about the lowest anchors. One place gives 1 for 50+ tools or a single trivial tool; another gives 2 for 26+ tools or a single tool. Treat 26+ as a warning and 50+ as a serious problem.

### Completeness
Are there obvious gaps in what the server covers?
- 5: full create/read/update/delete or lifecycle coverage, no dead ends
- 4: minor gaps an agent can work around
- 3: notable missing operations, for example create and get but no update or delete
- 2: gaps that will cause agent failures
- 1: severely incomplete for its stated purpose

## Shadowing Risk

A tool is *shadowed* when a cheaper sibling answers the same question, so agents tend to call the cheap one even when the richer one is right. It's reported next to the score as a flag and doesn't change the score.

**Invocation cost** of a tool is roughly:
- 1 for each required field, counted through the whole required subtree
- plus 2 for each level of nesting beyond the first
- plus 2 for each union choice, not counting nullable unions or enum values

A tool with no arguments costs 0.

**Prefilter.** A pair of sibling tools is a candidate when the dearer tool costs at least twice the cheaper one *and* the difference is at least 4. Each tool proposes at most its single dearest qualifying sibling. The spec calls these constants uncalibrated.

**Confirmation.** An LLM then checks whether the two purposes really overlap. Only pairs with both real overlap *and* real cost asymmetry are flagged, on the dearer tool, naming the cheaper one.

Cost asymmetry alone is fine. A cheap `get_repo` and an expensive `search_code` don't overlap, so they aren't flagged. A cheap list-everything tool next to a filtered query tool over the same data is the typical real case.

**Fixes, best first:**
1. Make the purposes clearly separate and say so in both descriptions ("For filtering by date or status, use `query_orders`").
2. Merge the tools, with the cheap form as the default arguments of the rich one.
3. Don't rely on ordering instructions ("always call X before Y"). The spec treats these as ineffective.
