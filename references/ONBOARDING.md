# Onboarding Block — Drop Into CLAUDE.md / AGENTS.md

Yegge: documenting ZFC in agent onboarding docs measurably reduced violations, and made the remaining ones fixable with two words. Paste the block below into any repo that orchestrates AI models.

---

```markdown
## ZFC — Zero Framework Cognition (this repo follows it)

This codebase delegates ALL cognitive decisions to AI models. Application code
is a thin, deterministic orchestration shell. When you reach a decision point,
send it to a model — never hack it client-side with pattern matching.

**Code MAY:** IO/plumbing; schema validation; policy enforcement (budget caps,
rate limits, approval gates, confidence thresholds on model-provided numbers);
mechanical transforms; state tracking; typed errors (`instanceof`, status
codes — never error-message prose).

**Code MUST NOT:** rank/score/select via heuristics or weights; decide task
ordering, parallelization, or retry strategy; infer complexity/scope/meaning;
classify by keywords or fallback decision trees; judge quality beyond
structural safety; parse model output or error text for meaning.

**Canonical sin:** detecting task completion by matching
`finished|done|complete` in output. Use a cheap-model call with an enum
schema: `{status: complete|in_progress|blocked|failed, evidence}`.

**The line is protocol vs. prose:** matching a contract you defined (status
codes, enum fields, SDK error classes, schema-validated output) is structure —
fine. Inferring from natural language is cognition — model's job.

**Cost objections:** route to the cheapest capable tier (Haiku-class for
classification/extraction/status checks), fix polling→event-driven first,
trim context. Never answer a cost problem with a heuristic.

**Flow for every model-orchestrating feature:**
gather raw context (IO only) → model makes the decision → validate structure
→ execute mechanically. Cognition lives ONLY in step 2.

If a reviewer says "ZFC violation!" — find the smuggled judgment in your code
and move it to a model call. No further explanation will be given or needed.
```

---

## Reviewer's Side

Your entire correction vocabulary:

| Situation | Say |
|-----------|-----|
| Heuristic where a model call belongs | **"ZFC violation!"** |
| Model call at a too-expensive tier | "Tier this down" |
| Structure check misfiled as violation | "Compliant — that's protocol, not prose" |

Resist explaining more. The shared vocabulary is the mechanism: onboarded agents self-correct from the two-word prompt, and long explanations invite relitigating the principle instead of fixing the line.

## Where to Put It

| Surface | Placement |
|---------|-----------|
| Claude Code | `CLAUDE.md` at repo root |
| Multi-CLI agent swarms | `AGENTS.md` (read-first file) |
| CI review agents | System prompt / review instructions |
| Humans | `CONTRIBUTING.md`, PR template checklist: "No cognition in client code?" |
