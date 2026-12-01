# agentharness

**The harness is the product.** This is a runnable field spec for building production AI agents.

`Agent = Model + Harness`. You rent the model, and you own everything around it. This repo implements the six harness subsystems that decide whether an agent survives real traffic, then measures what each one is worth.

![Same model, two harnesses](assets/naive_vs_engineered.png)

*The same simulated model runs in a naive harness and in an engineered one. pass^5 goes from 8% to 92%, cost per successful task from $4.37 to $0.36, and silent failures from 46% to 0. See [what's simulated](#whats-real-and-whats-simulated).*

---

## Why this exists

Most agent demos look great on one run and fall apart in production. The model is rarely the cause. Errors compound: a step that works 95% of the time, repeated over 20 steps, gives an agent that succeeds about 36% of the time. Leaderboards report **pass@k**, but users experience **pass^k**.

This notebook treats the harness as a set of engineering subsystems you can build, test and measure.

| # | Subsystem | What it implements |
|---|---|---|
| 1 | **Context** | Token-budgeted context manager, threshold compaction, pinned constraints, cache-friendly stable prefix |
| 2 | **Tools** | Tool registry with schema validation, task-shaped tools, pagination, errors written as instructions |
| 2b | **Code mode** | Model-written code against a typed SDK in a restricted sandbox (AST allow-list, no imports/dunders) |
| 3 | **Verification** | Tiered verifiers (deterministic state checks → rubric grader → human) that grade the world, not the transcript |
| 4 | **Control & state** | Step/token/$ budgets, checkpoint + resume, idempotency keys, stall detection, human approval gates |
| 5 | **Security** | Guard against the "lethal trifecta" (private data + untrusted input + exfiltration channel), egress allowlist, provenance tagging |
| 6 | **Economics** | Cost-per-successful-task model, small vs frontier break-even, prompt-caching savings |

It ends with an **eval runner** (pass@1, pass^5, cost per success, silent-failure and unsafe-action rates), a **failure taxonomy** that maps every failure to the subsystem that owns the fix, an **ablation study**, and an automated **ship-gate checklist**.

## Highlights

- **Reliability math, checked by simulation:** closed-form p^n and pass@k / pass^k confirmed with Monte Carlo.
- **330× less context** from one well-designed search tool vs a "list everything" tool over the same backend.
- **Crash-safe refunds:** the process is killed after the write and before the checkpoint, resumes, and the refund still happens exactly once.
- **Prompt injection contained architecturally:** a support ticket that tries to send customer emails to an outside server is blocked by policy, not by hoping the model refuses.
- **"The cheap model is 2.3× more expensive"** once you count what failures cost, with the break-even point.

![Ablation](assets/ablation.png)

*No single subsystem gets you there. Verification moves reliability most, tool design and context cut cost, and security and idempotency remove the failures that hurt most.*

## Quick start

```bash
git clone https://github.com/sanikacentric/agentharness.git
cd agentharness
pip install -r requirements.txt
jupyter notebook harness_agent.ipynb
```

No API keys are needed. The notebook runs offline in under a minute.

### Running against a real model (optional)

§12 has adapters for **Claude**, **OpenAI** and **Gemini** behind one `LLMPolicy` interface. They are only called when you opt in:

```bash
pip install anthropic          # or: openai / google-genai
export RUN_LIVE=1
export PROVIDER=claude         # claude | openai | gemini
export ANTHROPIC_API_KEY=...   # matching key for your provider
export ANTHROPIC_MODEL=...     # model ID from your provider's docs
```

## What's real and what's simulated

- **Real:** the math and every harness component: context manager, tool registry, sandbox, verifiers, loop controller, checkpointing, idempotency store, trifecta guard, cost meter, eval runner. They're small, dependency-free implementations you can lift into a codebase.
- **Simulated:** the *model* in §10–11. A `SimulatedPolicy` with an explicit, tunable error model (tool overload, context degradation, opaque errors, hallucinated "done", loops, injection susceptibility, a capability gap) keeps results deterministic and free. Those numbers show the **mechanism**. They are **not benchmark claims**. Change `Assumptions` to match your own traces, or plug in a real model.

Other caveats: token counts use a ~4 chars/token heuristic, and the §5 sandbox is illustrative. Production code execution needs OS-level isolation (container/VM, resource quotas, network policy).

## Repo layout

```
agentharness/
├── harness_agent.ipynb   # the notebook (pre-executed, outputs included)
├── requirements.txt
├── assets/               # charts used in this README
└── README.md
```

## Further reading

- Anthropic Engineering: *Building effective agents*, *Writing effective tools for agents*, *Effective context engineering for AI agents*, *Code execution with MCP*
- Yao et al., *τ-bench*, the source of the pass^k reliability framing
- Simon Willison on the *lethal trifecta* and the dual-LLM pattern
- Model Context Protocol specification

## Author

**Sanika Tungare**, Principal Engineer, Agentic AI Systems. I build agent platforms, evaluation systems and AI adoption at enterprise scale.

Companion LinkedIn carousel: *"The harness is the product."* Issues, critiques and forks are welcome.

## License

MIT
