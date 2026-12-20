---
title: "Training-related model risks"
chapter: "4b"
part: "Part II. Threats"
---
# 4b. Training-related model risks

A model can be compromised before it is ever used: through poisoned training data or tampered weights. Unlike the behavior risks in chapter 4a, which are learned by accident, these are planted on purpose.

## Outline

- The threat is planted before use: through training data or weights. OWASP LLM04:2025 Data and Model Poisoning.
- Difference from 4a: there the tendency is learned by accident (reward); here it is planted on purpose.

### How

- Pre-training poisoning: models learn from the internet, and anyone can write to it.
- Fine-tuning and embedding poisoning.
- Backdoor: normal behavior until a trigger; a "sleeper agent" that ordinary tests don't catch.
- A swapped model in a public repository; the file can execute code on load (pickle).

### Model substitution (model supply chain)

- The developer swaps the model for an unvetted one (cheaper, faster, "someone's quantized version") and pulls a third-party artifact into the system. The same supply chain as ASI04 / OWASP LLM03, only for models.
- Pickle: loading a model file executes code on the machine. Models with malicious code have already been found on Hugging Face (JFrog).
- Lookalike names: a copy of a well-known model under almost the same name (like package typosquatting).
- `trust_remote_code`: allows running code from the model's repository.
- Even without malicious code: poisoned weights or a backdoor that ordinary tests don't catch.
- Defense: only vetted authors/organizations; pin the version and hash; safetensors; `trust_remote_code` off; scan model files; an internal registry of approved models; treat a model change like a dependency change, through review.

### How much it takes

- Anthropic + UK AISI + Alan Turing Institute, Oct 2025.
- Models of 600M–13B; 100 documents are not enough, 250+ is reliable.
- What matters is the absolute number, not the share: a bigger model costs no more to poison.
- Caveats: a simple backdoor (gibberish on `<SUDO>`), models smaller than the flagships.

### Defense

- We don't control training → the model is not a security boundary.
- Permissions, code checks, plan + human: the backdoor fires, but there is nothing to act with.
- Models from trusted sources; safetensors instead of pickle.
- Your own fine-tuning: data provenance and versioning (ML-BOM, CycloneDX).
- Red teaming, anomaly monitoring.

Sources: [Anthropic](https://www.anthropic.com/research/small-samples-poison) · [UK AISI](https://www.aisi.gov.uk/blog/examining-backdoor-data-poisoning-at-scale) · [OWASP LLM04](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)
