# taruki11

Engineer working on LLM agents, evaluation harnesses, and RL post-training. I care about
auditable harnesses, reproducible evaluation, and correctness in the frameworks I use.

## Selected projects

- **evidenceagent-rl-code** — Evidence-grounded agentic-RL research code: a state-externalizing
  harness with an enforceable evidence firewall, state-anchored turn credit for multi-turn
  rollouts, and deterministic offline replay.
- **gemma4-developer-agent-code** — Audit and evaluation scripts for a repository-level coding
  agent: tool-call compatibility, failure attribution, and patch verification. Measurement notes
  in [gemma4-developer-agent](https://github.com/taruki11/gemma4-developer-agent).

## Open-source contributions

Merged upstream fixes:

| Project | PR | Change |
| --- | --- | --- |
| UKGovernmentBEIS/inspect_ai | [#5929](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5929) | Match `--sample-id` globs against visible sample IDs; numeric zero-padding no longer hides matches. |
| docling-project/docling-core | [#1063](https://github.com/docling-project/docling-core/pull/1063) | Render multi-line plain table cells as `<br>` in HTML export. |
| datalayer/jupyter-mcp-server | [#497](https://github.com/datalayer/jupyter-mcp-server/pull/497) | Preserve JSON values in notebook output resources instead of stringifying them. |

Current upstream work: NVIDIA-NeMo/Gym [#7547](https://github.com/NVIDIA-NeMo/Gym/pull/7547) (recovery accounting for output-budget refits, in review).
