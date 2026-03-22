# prompt-kit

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

## Sources

- Chain-of-Thought: Wei et al. (2022) — [arXiv:2201.11903](https://arxiv.org/abs/2201.11903)
- ReAct: Yao et al. (2022) — [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- Tree of Thoughts: Yao et al. (2023) — [arXiv:2305.10601](https://arxiv.org/abs/2305.10601)
- Lost in the Middle: Liu et al. (2023) — [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- Prompt Pattern Catalog: White et al. (2023) — [arXiv:2302.11382](https://arxiv.org/abs/2302.11382)

## License

MIT. Take what's useful.
