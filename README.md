# Sparking AI Skills

Skills for product builders, compatible with Claude Code, Antigravity, and Codex.

## Skills

| Skill | Description | Output |
|-------|-------------|--------|
| `/pm-market-research` | Market research and opportunity discovery | `docs/prd/research-*.md` |
| `/pm-competitor-analysis` | Competitor feature analysis (optional) | `docs/prd/competitor-*.md` |
| `/pm-prd` | PRD with user flow | `docs/prd/prd.md`, `docs/prd/user-flow.md` |
| `/tech-stack` | Technology stack decisions | `docs/tech/stack.md` |
| `/tech-arch` | Top-level system architecture | `docs/tech/architecture.md` |
| `/ui-spec` | Page specs and Stitch AI prompts | `docs/ui/pages/*.md`, `docs/ui/prompts/*.md` |

## Workflow

```
/pm-market-research → /pm-prd → /tech-stack → /ui-spec
              ↓                                    ↘ /tech-arch
/pm-competitor-analysis (optional)
```

## Installation

### Claude Code

```bash
/plugin marketplace add sparktech-ai/skills
/plugin install product-builder@sparktech-ai
```

Then restart Claude Code to activate the skills.

### Antigravity

```bash
agy plugin install https://github.com/sparktech-ai/skills
```

### Codex

Install skills using Codex's built-in `$skill-installer`:

```text
$skill-installer install https://github.com/sparktech-ai/skills/tree/main/skills
```

Then restart Codex to activate the skills.
