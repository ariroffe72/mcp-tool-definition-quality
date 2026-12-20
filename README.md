# mcp-tool-definition-quality

[![skills.sh](https://skills.sh/b/ariroffe72/mcp-tool-definition-quality)](https://skills.sh/ariroffe72/mcp-tool-definition-quality)

An [agent skill](https://agentskills.io) that helps coding agents write and review MCP tool definitions (names, descriptions, input and output schemas, annotations) so other agents can choose the right tool and call it correctly.

It uses the **Tool Definition Quality Score (TDQS)**, an open specification by [Glama](https://glama.ai), as its rubric:
<https://github.com/glama-ai/tool-definition-quality-score>

## Install

```sh
npx skills add ariroffe72/mcp-tool-definition-quality
```

To install only this skill, for Claude Code, in your user directory:

```sh
npx skills add ariroffe72/mcp-tool-definition-quality --skill mcp-tool-definition-quality -a claude-code -g
```

Requires Node.js 22.20 or later. You can also copy `skills/mcp-tool-definition-quality/` into your agent's skills folder by hand.

## What it does

- **Writing tools:** applies a six-point checklist in TDQS weight order: purpose, when to use, behavior, parameters, size and structure, completeness. It also enforces two hard rules: never contradict the annotations, and avoid shadowing.
- **Reviewing tools:** estimates scores per dimension, flags problems, and suggests rewrites.
- **Reviewing a whole server:** checks how the tools work as a set (disambiguation, naming, tool count, coverage, shadowing).
- **Works across frameworks:** guides changes in the framework's own idioms (FastMCP; the official Python, TypeScript, and Go SDKs; others in general terms) and checks what the server actually sends in `tools/list`.

The detailed rubric lives in `references/` and is loaded only when it's needed.

## What it doesn't do

It covers how a tool definition reads to an agent, nothing more. It doesn't cover implementation, security, or an organization's house style. It's meant to work alongside other skills, such as your company's own tool-building skill: their conventions come first, and this skill points out where a convention costs TDQS points.

Scores it gives are estimates. Official TDQS scores come from Glama's own model runs.

## Layout

```
skills/mcp-tool-definition-quality/
  SKILL.md                      always loaded: scope, checklist, workflow
  references/tool-rubric.md     per-tool dimensions, gates, arithmetic, tiers
  references/server-coherence.md  server-level dimensions and shadowing
  references/frameworks.md      FastMCP and official SDK idioms, viewing tools/list
  references/examples.md        before-and-after rewrites
```

## Attribution

TDQS is created and maintained by Glama ([glama.ai](https://glama.ai), [tdqs.dev](https://tdqs.dev)). This project isn't affiliated with or endorsed by Glama. The skill summarizes the spec in its own words and doesn't reproduce its prompts or calibration examples. Where they differ, the spec is authoritative.

## License

The contents of this repository are licensed under [MIT](LICENSE). That license doesn't extend to the TDQS specification itself, which belongs to its authors.
