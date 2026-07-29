# The Essay, Distilled

> Source: Steve Yegge, [Zero Framework Cognition: A Way to Build Resilient AI Applications](https://steve-yegge.medium.com/zero-framework-cognition-a-way-to-build-resilient-ai-applications-56b090ed3e69), Medium, October 22, 2025. This is a faithful distillation for grounding, not a reproduction — read the original.

## Origin Story

Yegge built four AI-enabled developer productivity tools in a year and hit the same wall in all of them: **AI agents consistently try to embed heuristic decision-making in client-side code** instead of delegating decisions back to models. The recurring offenses:

- Regex/keyword matching to detect task completion ("finished", "done", "complete")
- Local pattern-matching standing in for semantic analysis
- Hand-built fallback decision trees for routing

Corrections didn't stick — agents acknowledged the problem, then reverted. Yegge eventually had a direct conversation with Claude about *why* this keeps happening, which produced both the formalized principle and its name (Claude suggested "Zero Framework Cognition"; Yegge found it "significantly snappier" than his running complaint).

The primal scene, in his words:

> "No! Bad! When we reach a decision point, *send it back to the model.* Don't try to hack this on the client side with regular expression matching!"

## The Principle

All reasoning and decision-making is delegated to AI models. The application framework stays **thin, safe, deterministic** — "pure orchestration," dumb pipes connecting to intelligent endpoints.

## Theoretical Lineage

| Foundation | Year | Contribution to ZFC |
|------------|------|---------------------|
| Fowler, *Refactoring* | 1999 | Write code for collaborators, not machines — collaborators now include AIs |
| Fowler & Lewis, "Smart Endpoints, Dumb Pipes" | 2014 | Microservices principle ZFC directly mirrors: dumb framework, smart model |
| Unix mechanism/policy separation | — | Orchestration = mechanism; cognition = policy |
| Karpathy, Software 2.0/3.0 | — | Software as "glue and piping that links models together"; ZFC achieves much of it today with "AI workers on short leashes" |

## The Resilience Argument

Yegge's one-sentence justification: **"Because regular expressions suck."**

- **Edge cases** — keyword matching for "finished" fails on synonyms ("concluded", "finalized"), non-English output, and context-specific phrasing. Models handle a multitude more cases.
- **Brittleness** — ZFC violations cause panic failures, retries, lower throughput, higher downtime, erratic behavior.
- **Graceful degradation** — an AI worker can respond to any situation with an orchestration request instead of failing silently: e.g., recognize its task is too large and request decomposition.
- **Decision distribution** — any judgment point can route to a model. His example: routing certain tasks to a specific model is ZFC-compliant *as long as an AI makes the routing decision*, not a pattern matcher in client code.

Memorable line: "ZFC-compliant apps are naturally resilient, because AIs can handle a multitude more edge cases."

## Cost, and the Tiering Answer

The main drawback is inference cost. The remedy is never a heuristic — it's the model pyramid:

- Haiku-class for high-volume low-cognition; Sonnet-class for medium; Opus-class (his coinage: **"Opuspensive"**) for hard reasoning.
- Have an AI classify work into explicit high/medium/low cognitive tiers; route each task to the smallest capable model.
- His estimate: **50–80% of coding-agent traffic** could use cheap models. Coding agents are the "poster child offenders" — everything goes to the medium (or smart + extended thinking) model.
- Three tiers are sufficient knobs; no finer-grained infrastructure needed.

## The Fix Pattern

Once agents are onboarded with the principle (via onboarding docs), the entire correction for any violation is:

> "ZFC violation!"

They "understand the issue without further explanation." Documenting ZFC in agent onboarding docs measurably reduced violations in his projects.

## Caveats He Grants

- **Scope** — all four apps were coding-agent tools; code generation is "its own (highly verifiable) unique space." He explicitly says: "I don't know if ZFC is right for all applications" — though the anti-pattern-matching core feels "kinda universal."
- **Effort** — "Building a truly self-healing workflow app is still a surprising amount of work. But I've found that ZFC at least gets you going in the right direction as soon as you set out."
- **Pragmatism** — dumb deterministic code never fully goes away. ZFC is a directional principle, not absolute dogma.
- **Vigilance** — he discovered "a huge violation while writing this post."

## The Ideal Workflow, In His Words

> "An AI decomposes it and sorts it. You file it, someone assigns workers, and then you have a dumb-pipe, ZFC-compliant orchestrator."
