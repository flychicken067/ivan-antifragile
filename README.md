**English** | [中文](README.zh-CN.md)

# ivan-antifragile

Anti-fragility stress test for any business decision — built on Taleb's complete six-book system, Kahneman's cognitive bias framework, and Austrian economic epistemology.

**Philosophy:** Fragile things are eventually exposed by time. Anti-fragile things get stronger with time. Know which one you're building before you commit.

## What You Get

For any decision, the skill produces:

- **Asymmetry score** — is the upside unlimited, the downside limited, or the reverse?
- **Black Swan scan** — what assumption, if wrong, collapses your entire thesis?
- **Survivorship bias filter** — are your supporting cases cherry-picked from the winners?
- **Cognitive bias audit** — which System 1 heuristic is secretly driving this decision?
- **Knowledge dispersion check** — who has information you don't? Who gets silenced if you decide centrally?
- **One change** — the single highest-leverage modification to make this decision more robust

See [`examples/sample-assessment.md`](examples/sample-assessment.md) for a complete real output.

## The Six Books

| Book | Core Question |
|------|--------------|
| Antifragile (Taleb) | Is the upside unlimited / downside limited? |
| The Black Swan (Taleb) | What's outside your model entirely? |
| Fooled by Randomness (Taleb) | How much of this is luck vs. structure? |
| Thinking, Fast and Slow (Kahneman) | Which cognitive bias is running your System 1? |
| Human Action (Mises) | Who holds the dispersed knowledge you can't see? |
| The Road to Serfdom (Hayek) | What unintended consequences does centralized control create? |

## Quick Start

```bash
git clone https://github.com/flychicken067/ivan-antifragile.git ~/.claude/skills/ivan-antifragile
```

In Claude Code:
```
/ivan-antifragile

Decision: [paste your decision or deployment plan]
```

## The Pipeline

```
ivan-concept → ivan-antifragile → ivan-judge
  拆概念          压力测试          多镜头判断
```

Run ivan-concept first if your decision contains vague language. Then ivan-antifragile. Then ivan-judge for full multi-lens verdict.

## Difference from 女娲.skill

| | 女娲.skill | ivan-antifragile |
|--|-----------|-----------------|
| What it distills | A person's mental model | A decision framework |
| Output | "Taleb would say..." | Fragility score + one change |
| Use case | Simulating a thinker's response | Stress-testing a real decision |
| Persona | Yes | No — framework only |

Part of the **ivan-\*** skill family. See also: [ivan-article](https://github.com/flychicken067/ivan-article), [ivan-enterprise](https://github.com/flychicken067/ivan-enterprise), [ivan-finance](https://github.com/flychicken067/ivan-finance), [ivan-concept](https://github.com/flychicken067/ivan-concept), [ivan-judge](https://github.com/flychicken067/ivan-judge)

## License

MIT
