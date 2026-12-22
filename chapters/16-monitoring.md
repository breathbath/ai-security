---
title: "Monitoring and incident response"
chapter: "16"
part: "Part V. Operations"
---
# 16. Monitoring and incident response

What to log, how to spot anomalies, what to do after an alert fires.

## Outline

### Layered detection

- Cheap code rules on all text fields: invisible characters, links, HTML, command phrases.
- Small classifiers: [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M), [ProtectAI DeBERTa](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2), or your own model fine-tuned on domain data.
- Embedding similarity against a database of known attacks; the database grows from public datasets and confirmed findings; keep false positives as a set of benign examples.
- A judge model only on flagged and borderline cases: explanation and filtering out false positives (lower the priority, don't discard).
- Additionally: a sandbox agent with canary tokens, author context, link and domain reputation, shape anomalies.
- Focus: free-text fields the agent reads (order notes, comments, addresses) — stored injection.
- Also watch integration behavior: e.g. one suddenly downloads the entire customer base.
- This is early detection, not a guarantee.

### When the monitoring itself is an AI agent

- Operations agents read errors and logs, investigate incidents and may also fix them. Outsiders can influence that telemetry, so it is untrusted input, just as it is for a coding agent (agentjacking, ch. 13).
- Demonstrated attack: by sending requests that cause errors, an attacker plants text in the telemetry and misleads the operations agent into actions that harm the infrastructure it manages ([Pasquini et al.](https://arxiv.org/abs/2508.06394)).
- This can be worse than with a coding agent: a developer may notice what the agent is doing, while an operations agent can act at night with production access and nobody watching. Azure SRE Agent, for example, has an autonomous mode that acts without approval; Microsoft recommends the review mode for production incidents, yet incident response plans default to autonomous ([Microsoft](https://learn.microsoft.com/en-us/azure/sre-agent/run-modes)).
- Defense: in production the agent investigates and proposes, a human approves (ASI08, ch. 3); read-only access by default; check the run mode of every response plan instead of trusting the default; strip or mask user-controlled fields in telemetry before the agent reads them. The authors of the attack report that such sanitization reliably blocks it ([Pasquini et al.](https://arxiv.org/abs/2508.06394)); an attacker who adapts to it is an open question.
