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
