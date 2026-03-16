# Madness Lab AI

We build practical AI tools for makers who ship fast and market smart.

No hype. Structured systems.

---

## What We Are Building

### :rocket: vLaunch — Launch Asset Engine

[![CI](https://github.com/madnesslabai-ai/vlaunch/actions/workflows/ci.yml/badge.svg)](https://github.com/madnesslabai-ai/vlaunch/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub release](https://img.shields.io/github/v/release/madnesslabai-ai/vlaunch)](https://github.com/madnesslabai-ai/vlaunch/releases)

Agent-first CLI that generates, reviews, and refines launch-ready assets from three inputs.

**3 inputs** (URL, description, audience) &rarr; **8 structured assets** (positioning, Product Hunt draft, Medium post, routing plan, directory listings, affiliate copy, checklist)

- Deterministic baseline — works offline, no API key needed
- AI-enhanced mode via Anthropic Claude (`--ai`)
- Cross-asset consistency checker catches messaging drift
- Review planner with structured refinement workflow
- 110 unit tests, CI on Node 18/20/22

```bash
npx vlaunch run --url "https://yourproject.com" --description "A tool that does X" --audience "indie hackers" --ai
```

[View repo &rarr;](https://github.com/madnesslabai-ai/vlaunch)

---

## Philosophy

- **File-based, CLI-first** — outputs you can inspect, edit, and version control
- **Deterministic by default** — AI enhances, never gates
- **Honest positioning** — tools that help you ship, not tools that claim to replace thinking
