---
name: zfc
description: >-
  Zero Framework Cognition (Yegge) — build AI apps as dumb pipes that delegate
  ALL cognition to models. Use when writing or reviewing code that orchestrates
  AI models, on "ZFC", "ZFC violation", "ZFC audit", or when tempted to add
  keyword-matching, ranking, completion-detection, or routing heuristics in
  client code. Also covers the identity/dedup discipline (authoritative
  anchors, never regex).
---

<!-- TOC: Core Insight | When to Use What | The Law | Compliant vs Violation | Boundary Cases | THE EXACT PROMPT | Compliant Flow | Cost & Routing | Audit Mode | Identity Discipline | Anti-Patterns | Disambiguation | References | Validation -->

# ZFC — Zero Framework Cognition

> **Core Insight:** "When we reach a decision point, *send it back to the model.* Don't try to hack this on the client side with regular expression matching!" — Steve Yegge
>
> The application is dumb pipes. The model is the smart endpoint. Every heuristic you write is a bet **against** model improvement — and the model improves every quarter.

Source: Steve Yegge, [Zero Framework Cognition: A Way to Build Resilient AI Applications](https://steve-yegge.medium.com/zero-framework-cognition-a-way-to-build-resilient-ai-applications-56b090ed3e69) (Oct 22, 2025). Distilled with quotes and caveats in [ESSAY.md](references/ESSAY.md).

## When to Use What

| Situation | Action |
|-----------|--------|
| Writing code that calls AI models | Apply the compliant/violation table below **before** writing logic |
| Agent wrote a keyword/heuristic hack | Say **"ZFC violation!"** — nothing more needed |
| Asked to "ZFC audit" a codebase | Follow [AUDIT-PLAYBOOK.md](references/AUDIT-PLAYBOOK.md) |
| Inference costs climbing | Tier-route, never add heuristics — [MODEL-ROUTING.md](references/MODEL-ROUTING.md) |
| Identity / dedup / entity-resolution work | [IDENTITY-DISCIPLINE.md](references/IDENTITY-DISCIPLINE.md) |
| New repo that orchestrates models | Drop in the onboarding block — [ONBOARDING.md](references/ONBOARDING.md) |
| Unsure if a specific line violates | Run the four litmus tests below |

---

## The Law

The application is a **thin, safe, deterministic orchestration shell**. It moves data, enforces structure and policy, and executes decisions. It never *makes* decisions that require judgment — those go to a model, every time, at the cheapest capable tier.

| Lineage | Contribution |
|---------|--------------|
| Fowler & Lewis, "Smart Endpoints, Dumb Pipes" (2014) | Intelligence at endpoints; infrastructure stays minimal |
| Unix: mechanism vs. policy | Orchestration is mechanism; cognition is policy |
| Karpathy, Software 3.0 | Apps become "glue and piping that links models together" |
| Fowler, *Refactoring* (1999) | Write code for your collaborators — now including AIs |

**Why it wins:**

- **Resilience** — models handle exponentially more edge cases than heuristics
- **Free upgrades** — every model release improves your app; heuristics never improve
- **Graceful degradation** — an AI worker *asks* for decomposition instead of failing silently
- **"Because regular expressions suck"** — Yegge's complete one-sentence justification

---

## Compliant vs. Violation

| ✅ Code may (structural) | ❌ Code must not (cognitive) |
|--------------------------|------------------------------|
| IO, parsing, serialization, persistence, indexing | **Rank / score / select** among alternatives via weights or heuristics |
| Schema validation, required fields, path-traversal guards, timeouts | **Plan / schedule** — decide task deps, ordering, parallelization, retry *strategy* |
| Policy: budget caps, rate limits, confidence thresholds, approval gates | **Analyze semantics** — infer complexity, scope, dependencies, "what's next" |
| Mechanical transforms: `${param}` substitution, compile, format, render | **Classify heuristically** — keyword routing, fallback decision trees, domain rules |
| State: lifecycle tracking, journaling, executing an escalation policy | **Judge quality** — opinionated validation beyond structural safety |
| Typed errors: SDK classes + `instanceof`, protocol status codes | **Parse prose for meaning** — error-message text, output keyword matching |

**The canonical sin:** detecting task completion by matching `finished|done|complete` in model output. Misses synonyms, non-English output, negations ("not done"), and every edge case the world invents next.

### The Four Litmus Tests

1. Is this a **semantic or judgment** decision? → model, not code.
2. Does it use **pattern matching, heuristics, or weights** to *decide*? → violation.
3. Is it **purely mechanical and deterministic**? → fine in code.
4. **Who decides — an AI or a pattern matcher?** Routing tasks to different models is compliant *as long as an AI made the routing decision*.

**One-line yardstick:** could a model-side change make this code path wrong? If yes, the decision belongs to the model.

---

## Boundary Cases — Where the Line Actually Is

The line is **protocol vs. prose**: matching on a *contract you defined* is structure; inferring from *natural language* is cognition.

| Case | Verdict | Why |
|------|---------|-----|
| `if (status === 429)` retry with backoff | ✅ | Protocol discriminant, fixed policy |
| `if (msg.includes("rate limit"))` | ❌ | Prose parsing — use typed errors |
| JSON-schema-validate model output, reject on mismatch | ✅ | Structural safety |
| `if (output.includes("done"))` | ❌ | Inference from prose — the canonical sin |
| Match a sentinel **you instructed** the model to emit | ⚠️ | Contract, so tolerable — but structured output is strictly better |
| `if (confidence < 0.7) escalate()` | ✅ | Policy threshold on a *model-provided* number |
| Compute the confidence score in code | ❌ | That's the judgment itself |
| Sort candidates by model-provided score | ✅ | Mechanical execution of the model's decision |
| Compute the ranking weights in code | ❌ | Local selection logic |
| Exponential backoff on 5xx, max 3 attempts | ✅ | Fixed retry policy |
| Decide *whether the answer is good enough* to skip retry | ❌ | Quality judgment |

Full catalog with before/after code for every violation class: [VIOLATIONS.md](references/VIOLATIONS.md).

---

## THE EXACT PROMPT — Fixing a Violation

When an agent (or human) writes a heuristic where a model call belongs, the entire correction is:

```
ZFC violation!
```

An agent onboarded with this skill self-corrects without further explanation. That's the point of the shared vocabulary — Yegge: agents "understand the issue without further explanation."

For repos that orchestrate models, put the drop-in block from [ONBOARDING.md](references/ONBOARDING.md) into CLAUDE.md / AGENTS.md so every agent arrives pre-onboarded.

**Stay vigilant:** Yegge found "a huge violation while writing this post." Understanding the principle does not immunize you.

---

## The Compliant Flow

Every model-orchestrating feature follows the same four steps:

```
┌────────────────────────────────────────────────────────────┐
│ 1. GATHER RAW CONTEXT              (IO only, zero          │
│    user intent, files, state        interpretation)        │
├────────────────────────────────────────────────────────────┤
│ 2. CALL MODEL FOR THE DECISION     (classify, select,      │
│    the ONLY place cognition lives   compose, order, judge) │
├────────────────────────────────────────────────────────────┤
│ 3. VALIDATE STRUCTURE              (schema, safety checks, │
│    never reinterpret meaning        policy enforcement)    │
├────────────────────────────────────────────────────────────┤
│ 4. EXECUTE MECHANICALLY            (run the decision       │
│    no second-guessing               without modification)  │
└────────────────────────────────────────────────────────────┘
```

If you find cognition in steps 1, 3, or 4 — that's the violation.

---

## Cost & Routing — the Only Legitimate Objection

ZFC's real drawback is inference cost. The ZFC answer is **never "add a heuristic"** — it's model tiering:

| Tier | Model class | Workload |
|------|-------------|----------|
| Low | Haiku-class | Classification, extraction, completion checks, routing |
| Medium | Sonnet-class | Composition, planning, most agent turns |
| High | Opus-class ("Opuspensive") | Deep reasoning, hard judgment calls |

- Have **an AI** decompose work into cognitive tiers; route each task to the cheapest capable model
- Yegge's estimate: **50–80% of coding-agent traffic** could run on cheap models today
- Three tiers are enough knobs — no finer-grained infrastructure required

Decomposition prompt, worked cost math, and routing patterns: [MODEL-ROUTING.md](references/MODEL-ROUTING.md).

---

## Audit Mode

On "ZFC audit": sweep for violation classes, classify each hit, prescribe the refactor. Full procedure with grep patterns, severity rubric, and report template: [AUDIT-PLAYBOOK.md](references/AUDIT-PLAYBOOK.md).

**Meta-note (the principle applied to itself):** the audit's greps are ZFC-compliant — regex *gathers candidates* (IO), while **you**, the model, make every violation judgment. A grep never files a finding.

High-yield candidate sweeps:

```bash
rg -in '\.(test|match|includes|contains|startswith)\(' | rg -i 'output|response|content|message|completion'
rg -in '\b(score|rank|weight|priorit)\w*\s*[=+]' --type-add 'code:*.{ts,js,py,go,rs}' -t code
rg -in 'if .*(done|finished|complete|success|fail)' -t code
```

---

## Identity & Entity Discipline — Flagship Application

The most common real-world ZFC violation class is **identity resolution by pattern**: "looks like a phone number," "has special chars," fuzzy-name matching as the entry point. The discipline:

| Rule | Statement |
|------|-----------|
| Resolution ladder | `email exact > email local-part > canonical ID lookup` — fuzzy match is last resort, never entry point |
| Anchor or tag | No authoritative anchor (email, domain, canonical ID) → **tag/mention**, never a canonical entity |
| Filename identity | Encode the authoritative ID in the name: `{date}-{slug}-{auth_id_last8}` — display names collide |
| Idempotent writes | `INSERT OR IGNORE` / `ON CONFLICT DO NOTHING` for all canonical creation |
| Walk source, not symptoms | Cleanup passes re-resolve from raw source data, never regex the materialized garbage |
| Unresolvable → `Unmapped` | File with available trace; never invent a canonical via inference |

Full rules, rationale, and the 290→1214-stub cautionary tale: [IDENTITY-DISCIPLINE.md](references/IDENTITY-DISCIPLINE.md).

---

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| Keyword-match completion detection | Misses synonyms, languages, negation | Model call: `{status, evidence}` schema |
| Local scoring/ranking algorithm | Encodes today's assumptions forever | Model picks; code validates pick ∈ candidates |
| Fallback decision trees | Brittle branches multiply per edge case | One model call with the full context |
| Parsing error-message prose | Breaks on wording changes | Typed errors, protocol status codes |
| "Cheaper to hardcode it" | Bets against model improvement | Route to Haiku-class tier instead |
| Fixing violations with long explanations | Wastes tokens, invites debate | Say **"ZFC violation!"** |
| 100%-compliance dogmatism | ZFC is directional, not doctrine | Move toward compliance; deterministic code never fully disappears |

---

## Disambiguation

| Term | Meaning | Relation |
|------|---------|----------|
| **ZFC (this skill)** | Yegge's Zero Framework Cognition — architectural principle | The default meaning in architecture/code contexts |
| "Zero-frame" audit posture | Reading code/artifacts cold, no trusted priors | Different concept — an *audit stance*, not architecture |
| ZFC (set theory) | Zermelo–Fraenkel with Choice | Coincidence; axiomatizing from trusted foundations is a happy pun |

---

## References

| Topic | Reference |
|-------|-----------|
| Yegge's essay, distilled with quotes & caveats | [ESSAY.md](references/ESSAY.md) |
| Violation catalog with before/after code | [VIOLATIONS.md](references/VIOLATIONS.md) |
| Full audit procedure, greps, report template | [AUDIT-PLAYBOOK.md](references/AUDIT-PLAYBOOK.md) |
| Cognitive tiering & cost math | [MODEL-ROUTING.md](references/MODEL-ROUTING.md) |
| Identity/entity resolution discipline | [IDENTITY-DISCIPLINE.md](references/IDENTITY-DISCIPLINE.md) |
| Drop-in CLAUDE.md / AGENTS.md block | [ONBOARDING.md](references/ONBOARDING.md) |

---

## Validation

A ZFC-compliant codebase:

- No regex/keyword tests against model output anywhere
- Every judgment call traces to a model invocation
- Code failures are structural (schema, timeout, policy) — never "the heuristic guessed wrong"
- Saying "ZFC violation!" to a resident agent produces a correct fix, unprompted
