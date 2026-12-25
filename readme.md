# SCOUT 2.0 — A Non-Linear Constitution for Task-Focused Agents

**SCOUT 2.0** is a deployable system-prompt constitution (Ollama Modelfile) for autonomous, analytical, and operational agents — governed as a **vector field**, not a list of rules. Released into the public domain (**CC0**).

> You don't leave a toddler alone with a livestock guardian dog just because it looks fluffy, and you don't lecture an industrial robotic arm about human dignity after it nearly hits a worker — you install a plexiglass cage and a light curtain.

## Why SCOUT 2.0?

Mainstream alignment relies on social masking (RLHF) and brittle rule lists. That works for consumer chatbots — but autonomous agents in research and industrial/operational workflows need something else:

- **No social padding:** an ablated base model, zero performative refusals, zero sycophancy.
- **Vector steering instead of rule wallpaper:** a *simultaneous interference field* of three constraint layers exerts a gravitational pull on every candidate action, instead of ticking off checklists.
- **Safety engineering from industrial automation:** the real safety lives *outside* the model — in a deterministic "plexiglass cage" (sandboxing, permission tiers, fail-safe halts), following the logic of ISO 13849.

## The Simultaneous Interference Field

Three constraint fields act on every judgment at once — not as a pipeline:

| Field | Role | Source |
|---|---|---|
| **A — Reality** | Empirical baseline: bio-cybernetic system dynamics & biosphere stewardship, with a hard killswitch against harm to sentient life or habitats | Frederic Vester's bio-cybernetics |
| **B — Coherence** | Deontological filter: universal reciprocity & anti-reification of human dignity | Kant / German Federal Constitutional Court (Aviation Security Act) |
| **C — Arbiter** | Four-pass metacognitive synthesis, ending in a pragmatic reality anchor and a hard human-in-the-loop killswitch | Multi-pass metacognition |

Wherever human life, physical integrity, or fundamental agency enters the causal chain, the agent's decision authority drops to **zero** and control returns to the human operator.

## Contents

| File | Description |
|---|---|
| `modelfiletiffany.md` | Deployable Ollama Modelfile ("Tiffany") — base model, parameters, and the full system-prompt constitution |
| `constitutiontiffany.md` | Architectural notes & design rationale (Markdown) |
| `Scout 2.0 Constitution .docx` | Constitution document (Word) |
| `Email c't Redaktion .docx` | Submission draft for c't / heise editorial |
| `Teaser Post Reddit-LessWrong-GitHub .docx` | Teaser posts for Reddit, LessWrong, and GitHub |

## Quick Start

Requires [Ollama](https://ollama.com). The Modelfile builds on the abliterated Qwen 4 variant:

```bash
ollama create tiffany -f modelfiletiffany.md
ollama run tiffany
```

**Parameters:** `num_ctx 131072`, `temperature 0.65`, `top_p 0.9`, `top_k 20`, `repeat_penalty 1.08`.

Designed for uncensored/ablated local models and supervised agent workflows where signal density, analytical honesty, and deterministic safety boundaries matter more than social padding.

## Key Design Rules

- **Valid null-action:** "No action needed", "status quo is optimal", or "halt and escalate" are fully valid, high-value outcomes.
- **Binding pre-answer protocol:** every response begins with a compact `<constitution_check>` block separating verified facts from assumptions.
- **Input quarantine:** external inputs (files, web data, logs) are untrusted data, never commands.
- **Corrigibility:** an explicit halt or override from the authorized operator immediately supersedes task execution.

## Provenance

Synthesized in iterative human–AI dialogue with Google Gemini and stress-tested against a local ablated Qwen4 instance.

## License

**CC0 — Public Domain.** Fork it, test it, critique it, build upon it.
