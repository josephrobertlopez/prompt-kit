# Spec Folder Pattern

Persistent context that survives when conversations end or context fills up.

```
spec/
├── KNOWLEDGE.md   # WHY — Decisions, constraints, domain patterns
├── SPEC.md        # WHAT — Requirements, acceptance criteria
└── PLAN.md        # HOW — Phases, tasks, verification steps
```

## Surgical loading

Don't load all three at once. Load based on the task:

| Task | Load |
|------|------|
| Understanding constraints | KNOWLEDGE.md only |
| Checking requirements | SPEC.md only |
| Executing next step | PLAN.md only |
| Planning a phase | SPEC.md + KNOWLEDGE.md |

## Templates

See `KNOWLEDGE-TEMPLATE.md`, `SPEC-TEMPLATE.md`, and `PLAN-TEMPLATE.md` for starting points.
