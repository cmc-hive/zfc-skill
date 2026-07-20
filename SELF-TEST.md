# Self-Test: zfc

## Purpose

Validate skill integrity: all referenced files exist, internal links resolve, frontmatter parses, and the doc set stays consistent with its own rules.

## Quick Validation

```bash
cd "$(dirname "$0")" 2>/dev/null || cd ~/.claude/skills/zfc

# Structure: every documented file exists
for f in SKILL.md SELF-TEST.md README.md \
         references/ESSAY.md references/VIOLATIONS.md references/AUDIT-PLAYBOOK.md \
         references/MODEL-ROUTING.md references/IDENTITY-DISCIPLINE.md references/ONBOARDING.md \
         assets/zfc-hero.png assets/zfc-audit.png; do
  [ -f "$f" ] || { echo "MISSING: $f"; exit 1; }
done

# Frontmatter present and named correctly
head -1 SKILL.md | grep -q '^---$' || exit 1
grep -q '^name: zfc$' SKILL.md || exit 1

# Every relative markdown link in SKILL.md resolves
grep -o '](references/[A-Z-]*\.md)' SKILL.md | tr -d '()]' | sed 's/^]//' | sort -u | \
  while read -r f; do [ -f "$f" ] || { echo "BROKEN LINK: $f"; exit 1; }; done

# Cross-links inside references/ resolve
( cd references && grep -ho '](\([A-Z-]*\.md\))' *.md | tr -d '()]' | sort -u | \
  while read -r f; do [ -f "$f" ] || { echo "BROKEN XLINK: $f"; exit 1; }; done )

# The essay URL is present (grounding intact)
grep -q 'steve-yegge.medium.com/zero-framework-cognition' SKILL.md references/ESSAY.md || exit 1

# Canonical fix-prompt appears verbatim
grep -q 'ZFC violation!' SKILL.md || exit 1

echo "zfc self-test: PASS"
```

## Semantic Spot-Checks (model judgment, not grep)

Per the skill's own rules, these need a reader, not a script:

- Does the Boundary Cases table still match [VIOLATIONS.md](references/VIOLATIONS.md) verdicts?
- Are model-tier examples in [MODEL-ROUTING.md](references/MODEL-ROUTING.md) still current?
- Does the ONBOARDING block still fit in one screen?
