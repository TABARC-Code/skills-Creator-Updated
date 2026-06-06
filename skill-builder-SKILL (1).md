---
name: skill-builder
description: 'Build, improve, test, classify, link, and maintain reusable skills using a split workflow: creative exploration,
  controlled handoff, structured engineering, practical Skill Creator execution, relationship contracts, and Dewey-style future
  indexing. Use this when creating a new skill system, improving an existing skill, organising sub-skills, preparing evals,
  auditing links, or building a scalable skill repository rather than a one-off prompt. Dewey: 005.120.'
metadata:
  author: TABARC-Code
  author_url: https://github.com/TABARC-Code/
  dewey_decimal_code: '005.120'
  classification_label: Computer programming, programs, and skill-building systems
---

# Skill Builder

Author: TABARC-Code  
Repository: https://github.com/TABARC-Code/

Use this as the main entry skill for the repo. It routes work to the correct sub-skill instead of trying to do everything in one swollen Markdown beast.

## Purpose

Turn rough ideas into reusable, tested, classified, and maintainable skills.

## Default Routing

```text
Creative Exploration Engine
→ Skill Handoff Bridge
→ Structured Skill Engineering System
→ Skill Creator
```

Use the sidecar sub-skills when needed:

- **Relationship Contract Engine** when skills, sub-skills, links, reciprocal contracts, chains, or relationship maps change.
- **Skill Classification Engine** when assigning or updating Dewey-style identity codes for listing, indexing, future discovery, or skill linking.

## Operating Rule

Do not let creative ideation certify itself. Do not let engineering smother early exploration. Use the bridge. Use classification for future retrieval. Use relationship contracts when links actually change behaviour.

## Token Limit Protocol

If the response limit is reached mid-task:

1. Stop at a clean section break.
2. Add a continuation marker on its own line: `CONTINUATION POINT: Next section covers [specific topic]`
3. Preserve structure so the next response continues cleanly from that point.
4. On continuation, resume from that exact point. Do not restate what was already covered.

## Expected Output

When building or updating a skill, produce:

1. a clear skill draft or patch
2. relevant eval/test material where useful
3. relationship contract updates where links changed
4. Dewey-style classification identity updates where listing or future discovery matters
5. brief notes saying what changed, without corporate fog machine language

## Sub-Skill References

This package contains exactly one installable `SKILL.md`. The operational sub-skills live as referenced instruction files:

- `creative-exploration-engine/SUBSKILL.md`
- `skill-handoff-bridge/SUBSKILL.md`
- `structured-skill-engineering-system/SUBSKILL.md`
- `skill-creator/SUBSKILL.md`
- `relationship-contract-engine/SUBSKILL.md`
- `skill-classification-engine/SUBSKILL.md`

Read only the referenced sub-skill file needed for the current phase. Do not treat these files as separately installable skills.
