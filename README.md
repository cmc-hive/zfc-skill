# zfc-skill — Zero Framework Cognition

![ZFC: dumb pipes, smart model](assets/zfc-hero.png)

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code) that operationalizes **Zero Framework Cognition** — Steve Yegge's architectural principle for resilient AI applications, from his essay [*Zero Framework Cognition: A Way to Build Resilient AI Applications*](https://steve-yegge.medium.com/zero-framework-cognition-a-way-to-build-resilient-ai-applications-56b090ed3e69) (Oct 2025).

> **The principle:** the application is dumb pipes. The model is the smart endpoint. When you reach a decision point, *send it back to the model* — never hack it client-side with pattern matching.

## What the skill gives you

| You say | It does |
|---------|---------|
| *(writing model-orchestrating code)* | Applies the compliant/violation decision tables and boundary-case rules |
| **"ZFC violation!"** | The two-word fix prompt — onboarded agents self-correct, no explanation needed |
| **"ZFC audit this codebase"** | Runs the full audit playbook: candidate sweeps, per-hit judgment, severity rubric, findings report |
| *(inference costs climbing)* | Tier-routing patterns instead of heuristic regressions |
| *(identity / dedup / entity work)* | The authoritative-anchor discipline: resolution ladder, four anchoring rules, no-regex identity |

## Contents

| File | What's in it |
|------|--------------|
| `SKILL.md` | Entry point — the law, the compliant/violation tables, the four litmus tests |
| `SELF-TEST.md` | Runnable integrity checks |
| `references/ESSAY.md` | Yegge's essay, distilled with quotes and caveats |
| `references/VIOLATIONS.md` | All 7 violation classes, with before/after code |
| `references/AUDIT-PLAYBOOK.md` | 5-phase audit: sweeps → judgment → report → fix wave |
| `references/MODEL-ROUTING.md` | Cognitive tiering and worked cost math |
| `references/IDENTITY-DISCIPLINE.md` | ZFC applied to identity and entity resolution |
| `references/ONBOARDING.md` | Drop-in block for `CLAUDE.md` / `AGENTS.md` |
| `assets/` | LEGO renditions of the principle |

![A detective finds a heuristic hack bolted into clean pipework, while the model sits unused](assets/zfc-audit.png)

*Above: a ZFC violation in its natural habitat — a duct-taped heuristic wedged into otherwise clean plumbing, while the model that should have been called sits glowing on a pedestal.*

## Install

```bash
git clone https://github.com/justakeyboardbetweenus/zfc-skill ~/.claude/skills/zfc
```

Claude Code picks it up as `/zfc` on next session. Verify with the self-test:

```bash
cd ~/.claude/skills/zfc && bash -c "$(awk '/^```bash$/{f=1;next}/^```$/{f=0}f' SELF-TEST.md)"
```

## The one-table summary

| ✅ Code may | ❌ Code must not |
|-------------|------------------|
| IO, parsing, persistence | Rank/score/select via heuristics |
| Schema validation, safety checks | Decide ordering, retries, parallelism |
| Policy: caps, gates, thresholds | Infer complexity, scope, meaning |
| Mechanical transforms | Classify by keywords / decision trees |
| State tracking, typed errors | Judge quality; parse prose for meaning |

**The line is protocol vs. prose:** matching a contract you defined (status codes, enums, schemas) is structure. Inferring from natural language is cognition — and cognition belongs to the model.

## Credits

- Principle and essay: [Steve Yegge](https://steve-yegge.medium.com/) — read the original.
- Skill structure follows the documentation conventions of [Jeffrey Emanuel](https://github.com/Dicklesworthstone)'s skill corpus.
- Illustrations: gpt-image-2.

## License

MIT with AI-Lab Rider — free for humans and companies; all rights void for OpenAI/Anthropic and affiliates, including any dataset, training, or evaluation use. See [LICENSE](LICENSE). The essay remains © Steve Yegge; this repo distills and quotes it with attribution.
