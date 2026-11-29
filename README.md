# prompt-kit

> **Status:** Active. This is the home of the prompt methodology; the guide, bootcamp and demo repos teach from it.
>
> **Family:** Prompt engineering

Reusable prompt engineering methodology. Cheat sheets, templates, and workflows I use daily.

This isn't a prompt library — it's a methodology. The prompts are examples. The framework is the point.

## What's here

| File | What | Steal this if... |
|------|------|------------------|
| `cheat-sheet.md` | One-page reference. Attention positioning, token density, core operations, pattern catalog. | You want a desk reference for daily prompting |
| `composition.md` | Deep dive on composition. Load/Chain/Compose, XML structure, parameterized templates, context management. | You're building multi-step workflows |
| `build-from-scratch.md` | How to build a 300-line prompt from a screenshot of a form. Layer by layer, test and fix. | You want to automate a painful manual task |
| `spec-folder/` | The three-file pattern: KNOWLEDGE.md + SPEC.md + PLAN.md. Persistent context that survives conversations. | You're doing complex multi-session work |

## The idea

Prompts are programs. Compose them like code.

```
Template (static) + Context (dynamic) = Output (novel)
```

Everything in this repo follows from that insight. The cheat sheet is the quick reference. The composition guide is the theory. The build guide is the practice.

## How this was built

Human + AI collaboration. I have the taste and the methodology. AI has the throughput. These prompts are the interface between the two.

The site at [jrlopez.dev](https://jrlopez.dev) was built entirely using these patterns — spec-driven development, lattice-ordered execution, AAF-informed content design. The teaching pages are the proof that the methodology works.

## Why this is safer than shell-script AI workflows

Most AI-assisted coding workflows give the AI direct shell access. Prompt injection in those setups can escalate to `rm -rf`, credential exfiltration, or arbitrary code execution. The attack surface is everything the shell can reach.

This methodology has no execution path from prompt to shell. Every artifact is markdown. Every template uses placeholder variables filled by humans, not expanded by shells. The AI generates text — never runs commands.

```
Shell-script workflow:  user prompt → AI agent → shell commands → your system
                        (injection here = game over)

prompt-kit workflow:    human writes spec → AI generates text → human reviews → human executes
                        (injection here = bad markdown, caught at review)
```

**What this buys you:**

- **No escalation path.** Even if malicious input gets into SPEC.md, the AI produces text. A human reviews before anything touches a system.
- **Built-in audit trail.** KNOWLEDGE.md → SPEC.md → PLAN.md → output. Every step is a file. Compliance teams can inspect the entire chain.
- **Blast radius = zero.** Nothing in the prompt chain needs access to secrets, APIs, or infrastructure. The spec files are pure domain knowledge.
- **Execution inversion.** The AI generates a script. The human reviews it. The human runs it. Prompt injection can corrupt the script text, but the human gate catches it before execution.

This isn't a workaround — it's the architecture. Regex-based guardrails [can't stop certain attack classes](https://jrlopez.dev/teaching/guardrails-engineers.html). The answer isn't better filters. It's separating declaration from execution and putting a human in the loop.

## Lattice-driven development and verified specs

The spec-folder pattern isn't just file organization — it's a dependency lattice. Each file depends on the one before it, and nothing ships until its dependencies are verified.

```
KNOWLEDGE.md (domain, constraints, decisions)
     ↓ verified by: human review
SPEC.md (requirements, acceptance criteria)
     ↓ verified by: human review + KNOWLEDGE consistency check
PLAN.md (phases, tasks, verification steps)
     ↓ verified by: human review + SPEC coverage check
OUTPUT (generated code, docs, artifacts)
     ↓ verified by: human review + PLAN compliance check
EXECUTION (human runs it)
```

This is a lattice — not a pipeline. The difference matters:

- **Pipeline:** A → B → C. If A is wrong, C is wrong. You find out at C.
- **Lattice:** A → B → C, but B is verified against A before C starts. If A is wrong, you find out at B. The error doesn't propagate.

Each layer has a verification gate. Nothing moves forward until the gate passes. This is the same principle as verified spec-driven development in formal methods — the spec IS the contract, and every output is checked against it.

**Why lattice ordering matters for AI workflows:**

AI is fast but unreliable. It will confidently generate wrong output. If you run a pipeline (prompt → code → deploy), a hallucination in the prompt becomes a bug in production. If you run a lattice (prompt → verify → code → verify → review → deploy), hallucinations get caught at verification gates before they propagate.

The spec-folder pattern makes the lattice concrete:
- KNOWLEDGE.md is the ground truth. Human-written, human-verified.
- SPEC.md is checked against KNOWLEDGE. Does it contradict any constraint? Does it miss any requirement?
- PLAN.md is checked against SPEC. Does every requirement have a task? Does every task have a verification step?
- OUTPUT is checked against PLAN. Does it satisfy the acceptance criteria?

At no point does the AI decide whether its own output is correct. Humans verify at every gate. The AI generates — humans validate. That's the loop.

## Sources

- Chain-of-Thought: Wei et al. (2022) — [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
- ReAct: Yao et al. (2022) — [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Tree of Thoughts: Yao et al. (2023) — [arXiv:2305.10601](https://arxiv.org/abs/2305.10601)
- Lost in the Middle: Liu et al. (2023) — [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- Prompt Pattern Catalog: White et al. (2023) — [arXiv:2302.11382](https://arxiv.org/abs/2302.11382)

## License

MIT. Take what's useful.
