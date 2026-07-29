# Model Routing — Paying for ZFC Without Crying

ZFC's only legitimate objection is cost: replacing code with model calls increases inference spend. The ZFC answer is **never a heuristic** — it's routing every delegated decision to the cheapest capable model.

## The Tier Pyramid

| Tier | Class | Example models (2026) | Workloads |
|------|-------|----------------------|-----------|
| **Low** | Haiku-class | Claude Haiku 4.5 | Classification, extraction, status/completion checks, routing, dedup judgment |
| **Medium** | Sonnet-class | Claude Sonnet 5 | Composition, planning, most agent turns, quality review |
| **High** | Opus-class ("Opuspensive") | Claude Opus 4.8, Fable 5 | Deep reasoning, hard judgment, adversarial verification |

Yegge's claims, worth internalizing:

- **50–80% of coding-agent traffic** could run on cheap models today; coding agents are the "poster child offenders" sending everything to medium-or-smart tiers.
- **Three tiers are enough knobs.** Don't wait for finer-grained infrastructure.

## The Routing Rule

**An AI makes the routing decision, not a pattern matcher.** This is litmus test #4 from the skill. Compliant routing means either:

1. **Static assignment by task type** — a human/AI decided *at design time* that "status checks go to Haiku" (a policy, executed mechanically), or
2. **Dynamic decomposition** — a model classifies incoming work into tiers at runtime.

What's forbidden: `if (prompt.length < 500) useCheapModel()` — that's a heuristic making a cognitive routing decision.

## THE EXACT PROMPT — Cognitive Decomposition

```
Decompose this work into discrete tasks. For each task, assign a cognitive
tier and one-line justification:

- low:    mechanical judgment — classify, extract, verify a simple property
- medium: composition — plan, write, transform with context
- high:   hard reasoning — architectural decisions, adversarial verification,
          ambiguity resolution

Return: [{task, tier, why}]
```

Run this on a **medium**-tier model. Route the resulting tasks accordingly. The decomposition call pays for itself the first time it moves a batch of status checks from Sonnet-class to Haiku-class.

## Worked Example — Completion Checking at Volume

An orchestrator checks agent-task status every 30 seconds across 20 agents. Naive version sends the full transcript tail to a medium model.

| Approach | Call profile | Relative cost |
|----------|-------------|---------------|
| ❌ Regex on output | free, wrong | Corrupted task state; retries; human cleanup |
| Medium model, full tail | 2,880 calls/day × large context | ~10–30× |
| **Low model, last message only, enum schema** | 2,880 calls/day × tiny context | **1×** |
| Low model + *event-driven* checks (on agent stop) | ~100 calls/day | ~0.03× |

The last row is the real lesson: most "we can't afford model calls" objections dissolve when the *orchestration* (when to check — mechanical, event-driven) is fixed before the *cognition* (what the status is — model).

## Cost-Control Levers (all ZFC-compliant)

| Lever | Type |
|-------|------|
| Route to cheapest capable tier | Policy |
| Event-driven instead of polling | Mechanism |
| Trim context to what the decision needs | Mechanism |
| Batch homogeneous judgments into one call | Mechanism |
| Cache identical (input → decision) pairs, keyed on content hash | Mechanism — replay of a *model* decision, not a new heuristic |
| Budget caps + escalation gates | Policy |

The cache row deserves care: caching a model's decision for a *byte-identical* input is mechanical replay. "Fuzzy-matching similar inputs to reuse a cached decision" is a similarity heuristic — violation.
