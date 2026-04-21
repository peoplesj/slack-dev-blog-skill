# Slack Dev Blog Skill

An AI skill for writing production-ready blog posts for [slack.dev/blog](https://slack.dev/blog). Designed to run inside Slack's native AI platform, enabling internal Slack employees (developer marketing, DevRel) to generate blog drafts as Slack Canvases.

## How It Works

1. Author provides a topic, category, and source material
2. The skill extracts the author's voice from writing samples or Slack history
3. **Phase 1:** Proposes a beat breakdown (narrative arc) for approval
4. **Phase 2:** Writes a full draft as a native Slack Canvas

## Files

| File | Purpose |
|------|---------|
| `slack-dev-blog-skill.md` | The skill definition (prompts, phases, guardrails, output format) |
| `slack-dev-blog-format-reference.md` | Patterns from ~20 published slack.dev posts (titles, openings, structure, tone, closings) |
| `slack-dev-blog-pipeline.md` | Pipeline diagram in markdown (workflow visualization) |
| `slack-dev-blog-pipeline.pdf` | Pipeline diagram in PDF |

## Key Design Decisions

- **Voice hierarchy:** Author's voice is primary. Slack DevRel voice is guardrails only.
- **No auto-generated URLs.** The skill never fabricates links. Authors provide reference URLs.
- **Single-author only.** Multi-author posts are explicitly out of scope.
- **Canvas output.** Final deliverable is always a native Slack Canvas titled `WORKING DRAFT - [Title]`.
- **Approval gate.** Beat breakdown must be approved before the full draft is written.
