# Identity & Entity Discipline — ZFC Applied to Data

The most damaging real-world ZFC violations aren't in agent orchestrators — they're in **identity resolution and entity management**. "Looks like a phone number," "has special chars," "single token, probably garbage" — pattern-matching encodes assumptions about *what bad data looks like*, and the world finds new ways to look bad.

The principled move: **axiomatize from the few facts you actually trust** — emails, canonical IDs, source-of-truth tables — and derive everything else. (Yes, the set-theory pun is free: build your universe from trusted axioms.)

## The Resolution Ladder

For resolving a person/account mention to a canonical identity:

```
1. email exact match            (authoritative)
2. email local-part match       (strong)
3. canonical ID lookup           (CRM / CS-platform / directory record)
4. fuzzy name match              (LAST resort — never the entry point)
```

If the ladder bottoms out: file as **`Unmapped`** with whatever trace is available. Never invent a canonical identity via inference — an unmapped record is recoverable; a wrong merge is poison.

## The Four Rules of Entity Anchoring

For knowledge graphs of People / Companies / Accounts:

### Rule 1 — Canonical creation requires an authoritative anchor

- People: an email address (CRM contact, captured participant email)
- Companies: a domain or CRM account ID
- **No anchor → no canonical.** Demote to a tag.

### Rule 2 — Mentions are tags, not stubs

"Competitor X was mentioned on the call" → `mentioned_companies: [X]` frontmatter, **not** a `[[Companies/X]]` stub. An LLM-extracted name with no anchor is a *mention*, not an identity. Tags stay queryable; they just don't pollute the entity universe.

### Rule 3 — Filename identity uses authoritative IDs

- Bad: `2026-05-12-customer-checkin.md` — recurring meetings collide on date+title
- Good: `2026-05-12-customer-checkin-{external_id_last8}.md` — collisions impossible

When materializing identity into a filesystem, the authoritative key goes in the name. The slug is decorative; the ID is identity.

### Rule 4 — Idempotent canonical writes

Race conditions and normalization mismatches **will** make find-or-create logic miss an existing canonical. Use `INSERT OR IGNORE` (SQLite) / `ON CONFLICT DO NOTHING` (Postgres). Duplicate INSERT attempts become no-ops instead of UNIQUE-constraint failures silently dropping N% of writes.

## Why All Four Together

| Missing rule | Failure mode |
|--------------|--------------|
| 1 | Entity folder bloats with thousands of low-evidence stubs from liberal LLM extraction |
| 2 | Real mentions have nowhere to go and vanish |
| 3 | Recurring meetings silently overwrite each other |
| 4 | UNIQUE-constraint bug silently blocks a fraction of all writes |

**Field report:** a meeting-ingest pipeline grew its Companies/ folder **290 → 1,214** in two weeks because the writer auto-created canonicals from LLM-extracted mentions with no anchor check. The fix was exactly these rules, plus a reconcile pass that demoted unanchored stubs back to frontmatter tags.

## Cleanup Passes: Walk Source, Not Symptoms

When cleaning corrupted identity data, **re-resolve from the raw source records** (participant details, CRM exports). Never regex the materialized garbage — that's symptom-chasing with the same tool that caused the disease.

## Implementation Checklist

1. Every canonical-creation function takes `anchored_only: bool`, **default `True`**
2. Callers with authoritative input (CRM seed/sync) override to `False`
3. Callers with mention-style input (LLM extraction) stay at default; empty return = "demote to tag"
4. Filenames: `{date}-{slug}-{auth_id_suffix}.{ext}`
5. All canonical INSERTs use the store's idempotent upsert primitive
6. Where genuine *judgment* is needed (is "Acme Corp" the same as "ACME Inc."?) — that's cognition: **send it to a model** with both records' evidence, don't write a string-similarity threshold
