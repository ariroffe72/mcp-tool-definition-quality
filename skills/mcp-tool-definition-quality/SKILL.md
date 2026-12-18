---
name: mcp-tool-definition-quality
description: "Improves how well MCP tool definitions (name, description, input/output schema, annotations) tell an AI agent what each tool does and when to use it, using Glama's Tool Definition Quality Score (TDQS) as the rubric. Use when writing, reviewing, or refactoring MCP tools or a server's tool set in any language or framework (FastMCP, the official Python/TypeScript/Go SDKs, and others), or when asked about TDQS or tool description quality. Works alongside other tool-building skills: it covers how a definition reads to an agent, not implementation, security, or house style."
---

# MCP tool definition quality

This skill helps write and review MCP tool definitions so an agent can pick the right tool and call it correctly. It applies the **Tool Definition Quality Score (TDQS)**, an open specification by [Glama](https://glama.ai) published at [glama-ai/tool-definition-quality-score](https://github.com/glama-ai/tool-definition-quality-score). The guidance here paraphrases that spec. This skill is not made or endorsed by Glama. Where this skill and the spec disagree, the spec wins.

## Scope: what this skill does and does not cover

It covers one thing: **how a tool definition communicates to an agent.** That means the name, the description, parameter and output schema documentation, MCP annotations, and how a server's tools read as a set.

It does not cover, and does not override:

- Implementation, transport, auth, error handling, or performance.
- Security review of what a tool is allowed to do.
- An organization's own conventions: naming style, description templates, required fields, tone, banned words.

**Using it with other skills.** This skill is often one of several in play, for example next to a company skill that defines how its MCP tools are built. When both apply:

1. Follow the other skill's conventions for structure, naming, and style.
2. Apply this skill's checklist inside those conventions.
3. If a convention would cost TDQS points (for example, a one-sentence description limit that leaves no room for usage guidance), follow the convention and state which TDQS dimension it affects. Don't silently override it, and don't silently drop the TDQS concern either.

A good TDQS score is evidence that a definition is clear to agents. It is not proof the tool is well designed, and it is not a target to game. Never add words, annotations, or schema detail that aren't true just to raise a score.

## The checklist

Apply these in order. They follow the spec's dimension weights, highest first.

1. **Purpose (25%).** One specific sentence: verb, resource, scope. "Lists open invoices for one customer," not "Invoice tool." If a sibling tool could be confused with this one, name it and say how they differ.
2. **When to use, when not (20%).** Say when the agent should pick this tool, and name the alternative for the cases it shouldn't.
3. **Behavior (20%).** Set MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) where they apply. Use the description for what annotations can't say: what gets deleted or overwritten, auth or permission prerequisites, rate limits, cost, side effects on other systems.
4. **Parameters (15%).** Give every input property a description; use `enum` for closed sets; give formats and units. Once more than 80% of parameters are described in the schema, the description doesn't need to repeat them: use it only for meaning the schema can't carry, such as how parameters interact.
5. **Size and structure (10%).** Key information first. Every sentence earns its place. Don't restate what the schema already says. Short is good; vague is not.
6. **Completeness for complexity (10%).** Match detail to the tool's complexity. Provide an output schema with described fields, so the description needn't explain return values. A bare `{"type": "object"}` counts for nothing.

Two rules that override the checklist:

- **Never contradict the annotations.** A description saying "creates" on a tool marked `readOnlyHint: true` drops Behavioral Transparency to 1 and raises a flag.
- **Avoid shadowing.** If two tools answer the same question and one is much cheaper to call, agents favor the cheap one. Make the purposes clearly separate and say so in both descriptions, or merge the tools. Naming a sibling to mark a boundary is fine; trying to impose an order ("always call X first") is not.

Two automatic penalties to avoid: an empty description scores 1.0 on everything, and a description that just repeats the tool name caps Purpose at 2.

## Workflow

**Work in the framework, judge the output.** Most servers generate their definitions from code: docstrings, type hints, schema libraries, struct tags. Make changes in that source, using the framework's own idioms, not in generated JSON. Judge quality from what the server actually sends in `tools/list`, because generators can drop descriptions or produce empty schemas. The JSON examples in this skill show what the server sends, not what to write. [references/frameworks.md](references/frameworks.md) shows how each checklist item maps to common frameworks and how to view `tools/list`.

**Writing or editing a tool:** draft the definition, run through the checklist, then show the result. If another skill sets the conventions, follow its format.

**Reviewing tools:** for each tool, report the weakest dimensions first, with a concrete rewrite. Use this shape unless the user or another skill asks for a different one:

```
<tool name>: est. TDQS <score> (tier <A–F>)
  Weak: <dimension> <score>/5: <why, one line>
  Flags: <any of: No Description, Tautological Description, Annotation Contradiction, Shadowing Risk>
  Suggested definition: <rewrite or diff>
```

Call scores estimates. The official score comes from Glama's own model run and can differ.

## Reference files: load only when needed

- [references/tool-rubric.md](references/tool-rubric.md): the six per-tool dimensions with 1–5 anchors, the automatic gates, the score arithmetic, and the tiers. Load it when you have to give numeric scores or the checklist doesn't settle a case.
- [references/server-coherence.md](references/server-coherence.md): the four server-level dimensions, the shadowing check, and the server score formula. Load it when reviewing or designing a whole server's tool set, or adding a tool that may overlap existing ones.
- [references/frameworks.md](references/frameworks.md): how to set each field in FastMCP and the official Python, TypeScript, and Go SDKs; a general approach for other languages; and how to view `tools/list` from any server. Load it when working in a codebase, not on raw JSON.
- [references/examples.md](references/examples.md): before-and-after rewrites. Load it when drafting and you want a model to follow.

## Attribution

TDQS is created and maintained by Glama ([glama.ai](https://glama.ai), [tdqs.dev](https://tdqs.dev)). Specification: <https://github.com/glama-ai/tool-definition-quality-score>. This skill summarizes the spec in its own words and reproduces none of its prompts or examples. For exact definitions, read the spec.
