# taruki11

Engineer working on LLM agents, evaluation harnesses, and RL post-training. I care about
auditable harnesses, reproducible evaluation, and correctness in the frameworks I use.

## Selected projects

- **evidenceagent-rl-code** — Evidence-grounded agentic-RL research code: a state-externalizing
  harness with an enforceable evidence firewall, state-anchored turn credit for multi-turn
  rollouts, and deterministic offline replay.
- **gemma4-developer-agent-code** — Audit and evaluation scripts for a repository-level coding
  agent: tool-call compatibility, failure attribution, and patch verification.
- **recllm-agent-code** — Agentic retrieval-augmented QA for recommendation knowledge: hybrid
  retrieval and reranking, tool orchestration, and citation auditing.
- **deep-ml** — Hand-written Deep-ML solutions and labs (attention variants, selective scan,
  tiny GPT), with an interactive progress site.

## Open-source contributions

Merged upstream fixes:

| Project | PR | Change |
| --- | --- | --- |
| UKGovernmentBEIS/inspect_ai | [#5929](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5929) | Match `--sample-id` globs against visible sample IDs; numeric zero-padding no longer hides matches. |
| docling-project/docling-core | [#1063](https://github.com/docling-project/docling-core/pull/1063) | Render multi-line plain table cells as `<br>` in HTML export. |
| datalayer/jupyter-mcp-server | [#497](https://github.com/datalayer/jupyter-mcp-server/pull/497) | Preserve JSON values in notebook output resources instead of stringifying them. |

Open pull requests under review in verl and docling-core.
