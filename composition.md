# Prompt Composition Cheat Sheet

**Core insight**: Prompts are programs. Compose them like code: templates + context = outputs.

---

## The Formula

```
Template + Context = Output
```

- **Template** (static): How to think about something - reusable structure
- **Context** (dynamic): What to think about - specific data, files, state
- **Output**: Novel result specific to that context

**Example**:
```
Template: "Analyze this codebase for security issues: $CODEBASE"
Context: $CODEBASE = ./src/**/*.js files
Output: Security report for YOUR JavaScript files
```

---

## Three Core Operations

### 1. Load
Bring artifacts into context.

```xml
<context>
<file path="./src/auth.py"/>
<command>!`git status --short`</command>
</context>
```

### 2. Chain
Output of step A becomes input to step B.

```
Step 1: Analyze requirements → requirements.md
Step 2: Load requirements.md → Generate plan → plan.md
Step 3: Load plan.md → Execute implementation
```

### 3. Compose
Combine template + context to get new output.

```
Base template: "Review code for $CRITERIA"
+ Context: CRITERIA=performance, FILE=api.py
= Performance review of api.py
```

---

## Context Management

**Reality**: Context windows are finite. Don't fight it - design around it.

### Surgical Loading
Load only what THIS step needs.

```bash
# Bad: Load entire repo
cat src/**/*.py

# Good: Load what this step needs
cat src/auth.py src/models/user.py
```

### Files That Survive Conversations

Create artifacts that persist across context boundaries:

- **DECISIONS.md**: Why choices were made
- **REQUIREMENTS.md**: What must be true
- **PLAN.md**: What to do, in order
- **CONTEXT.md**: Current state, next steps

These are loaded into fresh contexts to continue work.

---

## Composition Patterns

### Static + Dynamic Composition

```
[Static Template]
Analyze the following code for $CRITERIA:
<code>$CODE</code>

Provide:
1. Issues found
2. Severity ratings
3. Fix recommendations

[Dynamic Context - User Provides]
CRITERIA: security vulnerabilities
CODE: <contents of auth.py>
```

### Layered Composition

Stack layers for complex prompts:

```
Base:      You are an AI assistant.
+ Role:    You are a senior Python developer.
+ Task:    Review this code for bugs.
+ Domain:  Focus on async/await patterns.
+ Output:  Provide markdown table of issues.
```

### Parameterized Templates

```bash
# Template with variables
TEMPLATE="Refactor $FILE to use $PATTERN. Output: $FORMAT"

# Instantiate
FILE=auth.py
PATTERN="dependency injection"
FORMAT="diff format"
```

---

## XML Tagging for Structure

### Basic Pattern

```xml
<task>
  <context>
    <files>
      <file path="./src/main.py"/>
    </files>
    <git_status>
      !`git status --short`
    </git_status>
  </context>

  <instructions>
    Refactor main.py to separate concerns.
  </instructions>

  <constraints>
    - Maintain backward compatibility
    - No new dependencies
    - Keep test coverage above 80%
  </constraints>

  <output_format>
    Provide refactored code with explanation.
  </output_format>
</task>
```

### Nested Context

```xml
<context>
  <requirements>
    <file path="./REQUIREMENTS.md"/>
  </requirements>

  <current_state>
    <architecture>
      <file path="./docs/ARCHITECTURE.md"/>
    </architecture>
    <implementation>
      <file path="./src/core/*.py"/>
    </implementation>
  </current_state>
</context>
```

### Referencing Sections

```xml
<instructions>
  Using the <requirements> from context,
  verify that <implementation> satisfies all criteria.
</instructions>
```

---

## Environment Variables

### Variable Patterns

```bash
# In templates
$VARIABLE      # User provides value
$PWD           # Current directory
$GIT_BRANCH    # Current branch
$FILE          # Target file
$SELECTION     # Selected text
```

**Example Template**:
```
Analyze $FILE in the context of $GIT_BRANCH branch.
Consider recent changes: !`git log -1 --oneline`
```

### Shell Expansion

```bash
# Execute command, include output
!`git status --short`
!`find ./src -name "*.py" | head -5`
!`grep -r "TODO" ./src | wc -l`
```

**Use case**: Dynamic context from current environment state.

---

## Dense Token Patterns (Pseudocode)

Use code instead of prose for specifications - fewer tokens, more precision.

### Specs as Code

```python
# Instead of: "The function should accept a user ID and return user data..."

def get_user(user_id: int) -> User:
    """
    Load user from DB
    Cache for 5min
    Return User(id, name, email, created_at)
    Raise UserNotFound if missing
    """
    pass
```

### Data Structures

```typescript
// Instead of describing the schema in paragraphs:

interface Config {
  api: {
    endpoint: string;      // Base URL
    timeout: number;       // Milliseconds
    retries: number;       // Max retry attempts
  };
  features: {
    caching: boolean;
    analytics: boolean;
  };
}
```

### State Machines

```python
# Instead of describing states and transitions:

class OrderState(Enum):
    PENDING = "pending"      # → CONFIRMED, CANCELLED
    CONFIRMED = "confirmed"  # → SHIPPED, CANCELLED
    SHIPPED = "shipped"      # → DELIVERED
    DELIVERED = "delivered"  # Terminal
    CANCELLED = "cancelled"  # Terminal
```

### File Operations

```bash
# Instead of explaining what to create:

mkdir -p ./src/{models,views,controllers}
touch ./src/models/{user,order,product}.py
cp ./templates/base.html ./src/views/
```

---

## Research-Backed Patterns

These are proven techniques from AI research.

### Chain-of-Thought (Wei et al., 2022)

Show reasoning steps before conclusion.

```
Solve this problem step-by-step:

Problem: $PROBLEM

Think through:
1. What do we know?
2. What do we need to find?
3. What's the approach?
4. Execute the approach
5. Verify the answer
```

### ReAct (Yao et al., 2022)

Think → Act → Observe loop for agentic tasks.

```
Task: $TASK

Loop:
  Thought: What should I do next?
  Action: Execute specific action
  Observation: What did I learn?

Repeat until task complete.
```

### Tree of Thoughts (Yao et al., 2023)

Generate multiple solution paths, evaluate, choose best.

```
Problem: $PROBLEM

Generate 3 different approaches:
1. Approach A: [description]
2. Approach B: [description]
3. Approach C: [description]

Evaluate each:
- Pros/Cons
- Complexity
- Risk

Choose best approach and execute.
```

### Decomposed Prompting (Khot et al., 2022)

Break complex tasks into subtasks with own prompts.

```
Main Task: Build authentication system

Subtasks:
1. Design schema → SCHEMA.md
2. Implement models → models.py
3. Create API endpoints → api.py
4. Write tests → test_auth.py

Each subtask gets a fresh prompt with its specific context.
```

---

## Meta-Prompting

AI generates prompts for other AI to execute.

### The Pattern

```
[Meta-Prompt - AI writes this]
Analyze codebase at $PATH.
Identify performance bottlenecks.
For each bottleneck, generate a prompt to fix it.

[Output - AI generates these]
Prompt 1: Optimize database queries in auth.py...
Prompt 2: Refactor caching in api.py...
Prompt 3: Parallelize data processing in worker.py...

[Execution - New AI instances run these]
Each prompt runs in fresh context with full attention.
```

### Fixed vs Free Parameters

| Type | Who Sets | When | Example |
|------|----------|------|---------|
| **Fixed** | Template author | Once, in template | Output format, constraints, quality criteria |
| **Free** | User | Each execution | File paths, specific requirements, context data |

**Template Example**:
```
[FIXED] Analyze code for production readiness.
[FIXED] Check: error handling, logging, performance, security.
[FREE] Target: $FILE
[FREE] Context: $CURRENT_ISSUES
```

### Workflow vs Current Flow

- **Workflow**: The reusable template (analyze → plan → implement)
- **Current Flow**: The actual text/data flowing through this run

```
Workflow (fixed):
  Step 1: Research → research.md
  Step 2: Plan → plan.md
  Step 3: Execute → implementation

Current Flow (this run):
  Step 1 input: "Build user authentication"
  Step 1 output: research.md with auth patterns
  Step 2 input: research.md + original request
  Step 2 output: plan.md with implementation steps
  Step 3 input: plan.md
  Step 3 output: auth.py, tests, docs
```

---

## Execution Types

### Output Execution
Produces artifacts, no environmental consequences.

```
Generate code → Returns code as text
Write documentation → Returns markdown
Design schema → Returns SQL/JSON schema
```

**Safe**: Nothing happens to your system unless you apply it.

### Agentic Execution
Shell commands, file writes, real consequences.

```bash
# These change your environment
git commit -m "Add feature"
npm install package
rm -rf ./dist
docker-compose up
```

**Risky**: Immediate real-world effects.

### User Gate
Decision point before consequences.

```
[AI Analysis]
I recommend these changes:
1. Delete unused files: old_*.py
2. Refactor auth system
3. Update dependencies

[User Gate]
Approve? (y/n)

[AI Execution - only after approval]
Executes approved changes
```

### Edit Mode vs Agent Mode

| Mode | Who Runs Commands | Use Case |
|------|-------------------|----------|
| **Edit Mode** | User runs | Learning, review, safety |
| **Agent Mode** | AI runs | Speed, automation, iteration |

**Edit Mode**:
```
AI: "Run this command: npm test"
User: [copies, runs, sees output]
User: [pastes output back to AI]
AI: [analyzes results, suggests next step]
```

**Agent Mode**:
```
AI: [runs npm test internally]
AI: [sees output]
AI: [decides next action]
AI: [executes without user intervention]
```

### Execution Inversion

Generate scripts for user to run (safety + auditability).

```bash
# Instead of AI running commands directly, AI generates:

#!/bin/bash
# Generated refactoring script
# Review before running

echo "Backing up files..."
cp -r ./src ./src.backup

echo "Applying changes..."
mv ./src/old_auth.py ./archive/
cp ./templates/new_auth.py ./src/auth.py

echo "Running tests..."
pytest ./tests/test_auth.py

echo "Done. Review changes before committing."
```

User reviews, understands, then executes.

---

## Practical Patterns

### Pattern: Analyze → Plan → Execute

```
# Step 1: Analysis (output execution)
Analyze $CODEBASE for technical debt.
Output: ANALYSIS.md

# Step 2: Planning (output execution)
Load ANALYSIS.md.
Generate remediation plan.
Output: PLAN.md

# Step 3: Execution (agentic, with user gate)
Load PLAN.md.
Show proposed changes.
[User approves]
Execute changes.
```

### Pattern: Iterative Refinement

```
Loop:
  1. Generate draft
  2. Evaluate against criteria
  3. Identify gaps
  4. Refine draft
  5. Repeat until criteria met

Criteria:
  - All requirements addressed
  - Code coverage > 80%
  - No security issues
  - Documentation complete
```

### Pattern: Context Handoff

```
# End of session
Generate CONTEXT.md:
  - What was accomplished
  - Current state
  - Next steps
  - Blockers/Decisions needed

# Start of new session
Load CONTEXT.md
Continue from where we left off
```

### Pattern: Surgical Extraction

```
# Don't load entire codebase
# Extract only what's needed

Task: Refactor auth module

Context:
  - auth.py (target)
  - user.py (dependency)
  - config.py (configuration)
  - test_auth.py (tests to maintain)

Ignore: Everything else
```

---

## Quick Reference Table

| Concept | What | When to Use |
|---------|------|-------------|
| **Template + Context** | Reusable structure + specific data | Every prompt |
| **Load** | Bring artifacts into context | Start of each step |
| **Chain** | Output → Input sequence | Multi-step workflows |
| **Compose** | Combine templates | Complex, layered tasks |
| **XML Tags** | Structure complex prompts | Nested context, clear sections |
| **$VARIABLES** | Parameterize templates | Reusable prompts |
| **!`commands`** | Dynamic context from shell | Current state needed |
| **Pseudocode** | Dense token specs | Technical specifications |
| **Chain-of-Thought** | Show reasoning | Complex problem solving |
| **ReAct** | Think-Act-Observe | Agentic tasks |
| **Meta-Prompting** | AI generates prompts | Parallel work, scaling |
| **User Gate** | Approve before execution | Risky operations |
| **Context Handoff** | Persist across sessions | Long-running projects |

---

## Common Mistakes

### 1. Fighting Context Limits
**Wrong**: Load entire codebase, hope AI figures it out.
**Right**: Surgical loading - only what THIS step needs.

### 2. Vague Instructions
**Wrong**: "Make the code better."
**Right**: "Refactor auth.py to use dependency injection. Maintain test coverage."

### 3. Mixing Analysis and Execution
**Wrong**: Analyze and fix in one prompt (contaminated context).
**Right**: Step 1: Analyze → report. Step 2: Fresh context, load report → fix.

### 4. No Persistence Strategy
**Wrong**: Long conversation, lose context, start over.
**Right**: Generate CONTEXT.md, DECISIONS.md - reload in fresh session.

### 5. Ignoring Token Density
**Wrong**: Prose descriptions of data structures.
**Right**: Code/pseudocode - fewer tokens, more precision.

---

## Tips for Success

1. **Think in pipelines**: Each step has clear input/output
2. **Name your artifacts**: ANALYSIS.md, PLAN.md, CONTEXT.md
3. **Keep templates reusable**: Parameterize with $VARIABLES
4. **Use XML for complex structure**: Nested context, clear sections
5. **Separate analysis from execution**: Fresh context = full attention
6. **Design for context limits**: Surgical loading, persistent artifacts
7. **Leverage pseudocode**: Dense, precise, efficient
8. **Add user gates**: Before risky operations
9. **Generate, don't execute**: Scripts for user review
10. **Iterate with criteria**: Define success, refine until met

---

## Real-World Example

### Task: Add feature to existing codebase

```
Step 1: Research
  Load: requirements.md, existing code structure
  Output: RESEARCH.md (how to implement, what to change)

Step 2: Plan
  Load: RESEARCH.md
  Output: PLAN.md (specific steps, file changes, tests needed)

Step 3: Review Plan
  [User gate: approve plan]

Step 4: Execute
  Load: PLAN.md
  For each step in plan:
    - Make changes
    - Run tests
    - Verify
  Output: Implementation + TEST-RESULTS.md

Step 5: Document
  Load: What was implemented
  Output: Update CHANGELOG.md, README.md
```

Each step runs in a fresh context. Artifacts (RESEARCH.md, PLAN.md) persist.

---

## Resources

### Deep Dive Documentation

For the theory behind this cheat sheet:

- **[01-COMPOSITION-INTUITION.md](./01-COMPOSITION-INTUITION.md)** - Core theory: why context is finite, the intuition stack, three operations, composition formula, environment portability
- **[02-SPEC-DRIVEN-DEV-THEORY.md](./02-SPEC-DRIVEN-DEV-THEORY.md)** - Implementation: spec folder pattern (KNOWLEDGE/SPEC/PLAN), behavioral modes, entry points, execution inversion

### Research Papers

- Chain-of-Thought: Wei et al. (2022) - [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
- ReAct: Yao et al. (2022) - [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Tree of Thoughts: Yao et al. (2023) - [arXiv:2305.10601](https://arxiv.org/abs/2305.10601)
- Decomposed Prompting: Khot et al. (2022) - [Semantic Scholar](https://www.semanticscholar.org/paper/Decomposed-Prompting:-A-Modular-Approach-for-Tasks-Khot-Trivedi/07955e96cbd778d0ae2a68f09d073b866dd84c2a)
- Lost in the Middle: Liu et al. (2023) - [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- PromptChainer: Wu et al. (2022) - [arXiv:2203.06566](https://arxiv.org/abs/2203.06566)

### Industry Tools

- [GitHub spec-kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) - Spec-driven development toolkit
- [Martin Fowler on SDD](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) - Analysis of spec-kit, Kiro, Tessl

**Key Principle**: Prompts are programs. Compose them with the same rigor you apply to code.

---

*This cheat sheet is a practical summary. For full theory and evidence, see the research docs above.*
