# Prompt Composition Cheat Sheet

**Core insight**: Prompts are programs. `Template + Context = Output`

---

## The Formula

```
Template (static)  + Context (dynamic) = Output (novel)
   ↓                    ↓                   ↓
How to think      What to think about   Result for THIS context
```

---

## Attention Positioning

LLMs pay unequal attention. Top and bottom get most focus.

```
┌─────────────────────────────────┐
│ TOP: Critical instructions      │ ← HIGH attention (primacy)
│ - Role, constraints, "never X"  │
├─────────────────────────────────┤
│ MIDDLE: Reference material      │ ← LOWER attention
│ - Code, data, examples          │
├─────────────────────────────────┤
│ BOTTOM: Task + output format    │ ← HIGH attention (recency)
│ - Specific ask, reminders       │
└─────────────────────────────────┘
```

**Sandwich technique**: Put critical constraints at TOP and BOTTOM.

---

## Token Density

| Format | Density | Best For |
|--------|---------|----------|
| Pseudocode | Highest | Technical specs |
| TOON / JSON collapsed | Very High | Tabular data to LLM |
| XML | High | Claude-to-Claude |
| YAML | Medium | Human-readable config |
| Prose | Low | Explanations |
| JSON formatted | Lower | Pretty-printed |

**Key insight**: Whitespace costs tokens. Collapse JSON for LLM input.

```python
# Dense (good) - 15 tokens
def get_user(id: int) -> User:
    """Cache 5min, raise NotFound"""
```

```
# Sparse (bad) - 45 tokens
The get_user function accepts an integer ID parameter
and returns a User object. Results are cached for 5
minutes. Raises NotFound if the user doesn't exist.
```

---

## Three Core Operations

### 1. Load
```xml
<context>
  <file path="./src/auth.py"/>
  <command>!`git status --short`</command>
</context>
```

### 2. Chain
```
Step 1: Analyze → requirements.md
Step 2: Load requirements.md → plan.md
Step 3: Load plan.md → implementation
```

### 3. Compose
```
Template: "Review code for $CRITERIA"
+ Context: CRITERIA=security, FILE=auth.py
= Security review of auth.py
```

---

## XML Structure

```xml
<objective>What and why</objective>
<context>Background, files to load</context>
<requirements>Specific instructions</requirements>
<constraints>What to avoid and WHY</constraints>
<output>Where to save, format</output>
<verification>How to confirm success</verification>
```

**Tag selection**:
- Simple task → objective, output, verification
- Complex task → add context, constraints
- Pattern demo → add examples
- Security risk → add security_checklist

---

## Foundational Patterns

| Pattern | Template |
|---------|----------|
| **Persona** | "You are an expert [role] with [skills]..." |
| **Few-shot** | 2-3 input → output examples |
| **Template** | "Respond in this format: [structure]" |
| **Chain-of-Thought** | "Think step by step" |

---

## Advanced Patterns

### ReAct
```
THINK: What should I do?
ACT: Do specific action
OBSERVE: Check result
→ Repeat until done
```

### Tree of Thoughts
```
1. Generate 3 approaches
2. Evaluate pros/cons each
3. Choose best, execute
```

### Meta-Prompting
Use AI to generate prompts for other AI to execute. Separates analysis from execution.

```
You (vague idea) → AI #1 (generates detailed prompt) → AI #2 (executes with fresh context)
```

**Why**: AI #1 asks clarifying questions, adds structure, success criteria. AI #2 gets clean, specific instructions with full attention.

```
Fixed template (reusable)  +  Free input (user provides)  =  Specialized prompt
     ↓                              ↓                              ↓
"Analyze for security"      Your specific code            Security review of YOUR code
```

### Extended Thinking Triggers
```
"Thoroughly analyze..."
"Consider multiple approaches..."
"Deeply consider implications..."
```
Use for: Complex decisions, security, trade-offs. Skip for: Simple tasks.

---

## Spec Folder Pattern

Persistent context that survives when conversations end or context fills up. Instead of re-explaining everything each session, load the relevant file.

```
spec/
├── KNOWLEDGE.md   # WHY - Decisions, constraints, patterns
├── SPEC.md        # WHAT - Requirements, acceptance criteria
└── PLAN.md        # HOW - Phases, tasks, verification
```

**Surgical loading** - Load based on task:
| Task | Load |
|------|------|
| Understanding constraints | KNOWLEDGE.md only |
| Checking requirements | SPEC.md only |
| Executing next step | PLAN.md only |
| Planning a phase | SPEC.md + KNOWLEDGE.md |

Never load all three at once - wastes context on irrelevant info.

---

## Prompt Chaining Pipeline

```
Research → Plan → Do → Refine
   ↓         ↓      ↓      ↓
 Gather   Design  Build  Improve
```

Each stage references previous output:
```xml
<context>
  @.prompts/001-auth-research/auth-research.md
  @.prompts/002-auth-plan/auth-plan.md
</context>
```

---

## Context Handoff

When context window fills up or you need to continue in a fresh session, create a handoff document. This captures everything needed to resume without information loss.

**When to create**: Context filling up, switching tasks, end of session, before major direction change.

```xml
<original_task>What was requested</original_task>
<work_completed>Files created/modified, decisions made</work_completed>
<work_remaining>Specific next tasks with file paths</work_remaining>
<attempted_approaches>What failed and why - avoid repeating</attempted_approaches>
<critical_context>Gotchas, assumptions, constraints discovered</critical_context>
<current_state>What's finalized vs still draft</current_state>
```

Save to `HANDOFF.md` or `CONTEXT.md`. Load at start of next session.

---

## Task Types

| Type | Use | Example |
|------|-----|---------|
| `auto` | Claude does it | Code, tests, builds |
| `checkpoint:human-verify` | Human checks result | UI layout, UX |
| `checkpoint:decision` | Human chooses direction | Tech selection |

```xml
<task type="auto">
  <name>Create login endpoint</name>
  <files>src/api/auth/login.ts</files>
  <action>POST accepting {email, password}, return JWT cookie</action>
  <verify>curl returns 200 with Set-Cookie</verify>
  <done>Valid → 200+cookie, Invalid → 401</done>
</task>
```

---

## Constitution Pattern

```markdown
# Constitution: [Project]

## NON-NEGOTIABLE
- Rule 1.1: [requirement]

## CONSTRAINTS
- MUST [do X]
- MUST NOT [do Y]

## QUALITY
✅ [good]
❌ [bad]
```

Put in: `.github/copilot-instructions.md` or `docs/adr/`

---

## BEFORE/AFTER Pattern

**Problem**: You want the LLM to change code in a specific way, but describing the change in words is imprecise.

**Solution**: Show examples of the exact transformation. LLMs pattern-match better than they follow abstract rules.

**Instead of this** (vague instruction):
```
"Update all database queries to use parameterized queries for security"
```

**Do this** (show the transformation):
```
Transform queries following this pattern:

BEFORE: db.query("SELECT * FROM users WHERE id = " + id)
AFTER:  db.query("SELECT * FROM users WHERE id = ?", [id])

BEFORE: db.query("DELETE FROM posts WHERE author = '" + name + "'")
AFTER:  db.query("DELETE FROM posts WHERE author = ?", [name])
```

**Why it works**: The LLM sees the pattern (string concatenation → placeholder + array) and applies it to any similar code it encounters. No ambiguity about what "parameterized" means.

**Use for**: Migrations, refactoring, style updates, API version upgrades, deprecated method replacements.

---

## Thinking Tags

```xml
<thinking>
Analyze problem...
Consider approaches...
</thinking>

<answer>
Based on analysis...
</answer>
```

Use for: Audit trail, complex decisions, debugging.

---

## Quick Reference

### Attention
| Position | Put Here |
|----------|----------|
| Top | Role, constraints, "never X" |
| Middle | Code, data, examples |
| Bottom | Task, output format, reminders |

### Operations
| Op | What |
|----|------|
| Load | Bring into context |
| Chain | Output → Input |
| Compose | Template + Context |

### Token Optimization
| Do | Don't |
|----|-------|
| Pseudocode | Verbose prose |
| Collapsed JSON | Formatted JSON |
| XML tags | Markdown headings |
| TOON for arrays | Nested JSON |

### Patterns
| Pattern | When |
|---------|------|
| Persona + Few-shot | Every prompt |
| Chain-of-Thought | Complex reasoning |
| ReAct | Multi-step with validation |
| Tree of Thoughts | Trade-off decisions |
| Meta-Prompting | AI generates prompts |
| Sandwich | Critical constraints |

### Persistence
| File | Contains |
|------|----------|
| KNOWLEDGE.md | Why (decisions) |
| SPEC.md | What (requirements) |
| PLAN.md | How (tasks) |
| CONTEXT.md | State (handoff) |

### Task Types
| Type | Who Acts |
|------|----------|
| auto | Claude |
| checkpoint:verify | Human checks |
| checkpoint:decision | Human chooses |

---

## Common Mistakes

| Wrong | Right |
|-------|-------|
| Load entire repo | Load only what this step needs |
| "Make it better" | "Refactor X to use Y pattern" |
| Analyze + fix in one prompt | Analyze → report → fresh context → fix |
| Buried critical instruction | Sandwich at top AND bottom |
| Prose for specs | Pseudocode |

---

## Resources

**Papers**:
- Attention Is All You Need (Vaswani 2017)
- Lost in the Middle (Liu 2023)
- Chain-of-Thought (Wei 2022)
- ReAct (Yao 2022)
- Tree of Thoughts (Yao 2023)

**Tools**:
- [TOON format](https://github.com/toon-format/toon)
- [GitHub spec-kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)

---

*Prompts are programs. Compose with rigor.*
