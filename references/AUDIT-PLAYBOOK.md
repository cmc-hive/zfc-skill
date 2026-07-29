# ZFC Audit Playbook

How to run a ZFC audit on a codebase that orchestrates AI models. Output: a findings report where every judgment was made by you (the model), never by a grep.

> **The self-referential rule:** regex in this playbook *gathers candidates* — that's IO, and ZFC-compliant. **A grep never files a finding.** You read each hit and judge it against the violation classes. If you catch yourself auto-filing every `rg` hit as a violation, you are yourself committing a ZFC violation.

## Phase 0 — Scope

Identify the files that actually orchestrate models. Everything else is out of scope.

```bash
rg -l --sort path 'anthropic|openai|claude|gpt-|gemini|model|llm|inference|completion' \
   -g '!node_modules' -g '!*.lock' -g '!dist' --ignore-case
```

Then map the orchestration surfaces: where are model calls made, where are their outputs consumed? The **output-consumption sites** are where violations live.

## Phase 1 — Candidate Sweep

Run all sweeps; collect `file:line` candidates. High-yield patterns:

```bash
# Prose-parsing of model output (V1, V7)
rg -in '\.(test|match|includes|contains|startswith|search)\(' -t ts -t js -t py -t go -t rust \
  | rg -i 'output|response|content|message|completion|result|text'

# Completion / status inference (V1)
rg -in '(finished|done|complete|success|fail|error)["\x27\)]*\s*(\)|,|in |&&|\|\|)' -g '*.{ts,js,py,go,rs}'

# Local scoring / ranking (V2)
rg -in '\b(score|rank|weight|priority|relevance)\w*\s*[=+*]' -g '*.{ts,js,py,go,rs}'

# Decision trees on extracted strings (V4)
rg -in 'elif .*in |else if \(.*(includes|contains)' -g '*.{ts,js,py,go,rs}'

# Error-prose parsing (V7)
rg -in '(str\(e\)|e\.message|err\.Error\(\))\.(lower|includes|contains|match)' -g '*.{ts,js,py,go,rs}'

# Complexity/scope inference from surface features (V5)
rg -in '(len|length|count|size)\s*[<>]=?\s*\d+' -g '*.{ts,js,py,go,rs}' | rg -i 'task|file|complex|split|chunk'
```

Expect heavy false positives — that's fine; the sweep is recall-oriented. Precision is Phase 2's job.

## Phase 2 — Judge Each Candidate

For every hit, read the surrounding function and decide:

1. **Is a judgment being made?** If purely mechanical (schema check, protocol discriminant, executing a model decision), mark `compliant` and move on.
2. **Which violation class?** V1 completion-detection, V2 ranking/selection, V3 planning/scheduling, V4 heuristic classification, V5 semantic analysis, V6 quality judgment, V7 prose parsing. (Definitions + before/after: [VIOLATIONS.md](VIOLATIONS.md).)
3. **Check the compliant exceptions** before filing:
   - Enum/status comparison on model-provided values → compliant
   - Threshold on model-provided confidence → compliant policy
   - Sorting by model-provided score → compliant
   - Protocol discriminants (429, error classes) → compliant
   - Sentinel the code *instructed* the model to emit → gray, note as improvement not violation

## Phase 3 — Severity

| Severity | Criterion | Example |
|----------|-----------|---------|
| **S1** | The heuristic makes a correctness-critical decision with no model backstop | Keyword completion-detection driving task state |
| **S2** | Heuristic decision, but guarded (fallback path, human review, low blast radius) | Keyword router with human triage downstream |
| **S3** | Works today, bets against model improvement | Local relevance scoring for a display order |

## Phase 4 — Report

Per finding:

```
[S1] V1 completion-detection — orchestrator/worker.ts:142
  What: task marked done when /complete/i matches agent output
  Failure: "not complete yet" → matches → task falsely closed
  Refactor: cheap-model status call, schema {status: enum, evidence};
            code keeps the enum check + state transition
  Tier: low (Haiku-class)
```

Summarize: counts by class and severity, the top-3 refactors by risk reduction, and the estimated tier-routing cost of the new model calls (audits die when the cost question has no answer — see [MODEL-ROUTING.md](MODEL-ROUTING.md)).

## Phase 5 — Fix Wave (when asked)

- One PR per violation cluster (same class + same subsystem), not per line
- Each fix follows the compliant flow: gather → model decides → validate structure → execute
- Add the [ONBOARDING.md](ONBOARDING.md) block to the repo's CLAUDE.md/AGENTS.md so the violations don't regrow
- Re-run Phase 1 sweeps after the wave; the diff should be judged, not assumed clean
