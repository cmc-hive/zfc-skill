# Violation Catalog — Before/After Code

Every class of ZFC violation, with real-shaped code. Pattern: the ❌ version encodes a judgment in code; the ✅ version moves the judgment to a model and keeps only structure, policy, and mechanical execution in code.

Schemas shown as TypeScript-ish for brevity; the pattern is language-agnostic. "Cheap model" = Haiku-class tier (see [MODEL-ROUTING.md](MODEL-ROUTING.md)).

---

## V1 — Completion Detection (the canonical sin)

```ts
// ❌ VIOLATION: inferring task state from prose
if (/(finished|done|complete)/i.test(agentOutput)) {
  markDone(task);
}
```

Fails on: "concluded", "finalized", "all wrapped up", non-English output, and the fatal one — **"not done yet"** matches `/done/`.

```ts
// ✅ COMPLIANT: the model judges; code validates structure and executes
const verdict = await cheapModel(agentOutput, {
  schema: {
    status: ['complete', 'in_progress', 'blocked', 'failed'],  // enum
    evidence: 'string',
  },
});
if (verdict.status === 'complete') markDone(task);   // enum check = structural
```

The `===` on an enum is **not** a violation — the model made the judgment; code mechanically executes a protocol-typed decision.

---

## V2 — Ranking / Scoring / Selection

```python
# ❌ VIOLATION: local weights encode today's assumptions forever
def pick_candidate(candidates, query):
    def score(c):
        return 0.5 * recency(c) + 0.3 * keyword_overlap(c, query) + 0.2 * len(c.links)
    return max(candidates, key=score)
```

```python
# ✅ COMPLIANT: model selects; code enforces the pick is legal
choice = model_call(
    f"Pick the best candidate for: {query}",
    context=candidates,
    schema={"chosen_id": "string", "reason": "string"},
)
assert choice["chosen_id"] in {c.id for c in candidates}   # structural safety
return by_id(choice["chosen_id"])
```

**Corollary:** `sorted(items, key=lambda x: x.model_score)` is compliant — the model produced the scores; sorting is mechanical.

---

## V3 — Planning / Composition / Scheduling

```ts
// ❌ VIOLATION: code decides ordering and parallelism from heuristics
const order = tasks.sort((a, b) => a.files.length - b.files.length); // "small first"
const parallel = tasks.filter(t => !t.path.includes('src/core'));    // "core is risky"
```

```ts
// ✅ COMPLIANT: model plans; code validates DAG + enforces policy caps
const plan = await model(taskDescriptions, {
  schema: { steps: [{ id, dependsOn: ['id'], parallelizable: 'boolean' }] },
});
assertAcyclic(plan.steps);                    // structural
const width = Math.min(maxWorkers, ...);      // policy cap, not judgment
execute(plan, { width });
```

Executing a **fixed** retry policy (3 attempts, exponential backoff on 5xx) is compliant. *Deciding* whether a semantic failure deserves retry is the model's call.

---

## V4 — Heuristic Classification / Routing

```python
# ❌ VIOLATION: keyword router with fallback decision tree
def route(msg):
    if "invoice" in msg.lower() or "payment" in msg.lower():
        return "billing"
    elif "crash" in msg.lower():
        return "support"
    return "general"   # the fallback branch is where dreams go to die
```

```python
# ✅ COMPLIANT: cheap-model classifier over a fixed label set
label = cheap_model(msg, schema={"queue": ["billing", "support", "general"],
                                 "confidence": "number"})
if label["confidence"] < 0.7:      # policy threshold on model-provided number ✅
    label["queue"] = "general"     # fixed escalation policy, not judgment
dispatch(label["queue"], msg)
```

Routing *between models* follows the same rule: an AI decides which tier handles a task; code executes the routing table.

---

## V5 — Semantic Analysis in Code

```ts
// ❌ VIOLATION: inferring complexity from surface features
const complexity = files.length > 10 || loc > 2000 ? 'high' : 'low';
if (complexity === 'high') splitTask(task);
```

```ts
// ✅ COMPLIANT: model assesses; code enforces the budget policy
const assessment = await model(taskContext, {
  schema: { tier: ['low', 'medium', 'high'], shouldDecompose: 'boolean' },
});
if (assessment.shouldDecompose) requestDecomposition(task);  // mechanical
```

---

## V6 — Quality Judgment in Validation

```ts
// ❌ VIOLATION: opinionated validation beyond structural safety
if (description.length < 50) reject('description too vague');
if (!description.includes('acceptance criteria')) warn('add acceptance criteria');
```

```ts
// ✅ COMPLIANT: structure in code, quality in the model
schemaValidate(description, { type: 'string', minLength: 1 });   // structural only
const review = await cheapModel(description, {
  schema: { adequate: 'boolean', gaps: ['string'] },
});
if (!review.adequate) surface(review.gaps);
```

Rule of thumb: code may check that a field **exists and parses**; whether it's **good** is cognition.

---

## V7 — Parsing Error Prose

```python
# ❌ VIOLATION: semantic parsing of error text
except Exception as e:
    if "rate limit" in str(e).lower():
        backoff()
```

```python
# ✅ COMPLIANT: typed errors + protocol discriminants
except RateLimitError:          # SDK error class — instanceof is structural
    backoff()
except APIStatusError as e:
    if e.status_code == 429:    # protocol discriminant, not prose
        backoff()
```

**The line: protocol vs. prose.** Status codes, SDK error classes, and enum fields you specified are *contract* — matching them is mechanical. Natural-language content is *semantics* — inferring from it is cognition.

---

## Gray Zone — Sentinels You Specified

```ts
await model(prompt + '\nEnd your reply with exactly: <<TASK_COMPLETE>>');
if (output.includes('<<TASK_COMPLETE>>')) ...   // ⚠️ tolerable
```

A sentinel **you instructed** the model to emit is a protocol, so matching it is contract-checking, not inference. But it's a weak protocol — models forget sentinels under pressure. Structured output (schema-forced tool call) is strictly better and turns the check into schema validation. Prefer it whenever the API supports it.

---

## Spotting Compound Violations

Real code stacks these. A "smart" retry wrapper that (a) parses the error message, (b) scores whether the response "looks truncated", and (c) decides to retry with a longer prompt is V7 + V5 + V3 in four lines. Refactor as one model call: "here is the request, response, and error — classify the failure and pick the next action from: retry_same, retry_decomposed, escalate, give_up." Code validates the enum and executes.
