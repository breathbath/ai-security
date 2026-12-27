---
title: "Training-related model risks"
chapter: "4b"
part: "Part II. Threats"
---
# 4b. Training-related model risks

A model can be compromised before it is ever used: through poisoned training data or tampered weights. Unlike the behavior risks in chapter 4a, which are learned by accident, these are planted on purpose.

## Outline

- The threat is planted before use: through training data or weights. [OWASP LLM04:2025 Data and Model Poisoning](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/).
- Difference from 4a: there the tendency is learned by accident (reward); here it is planted on purpose.

### How

- Pre-training poisoning: models learn from the internet, and anyone can write to it ([UK AISI](https://www.aisi.gov.uk/blog/examining-backdoor-data-poisoning-at-scale); poisoning web-scale datasets is practical: [Carlini et al.](https://arxiv.org/abs/2302.10149)).
- Fine-tuning and embedding poisoning ([OWASP LLM04:2025](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)).
- Backdoor: normal behavior until a trigger; a "sleeper agent" that ordinary tests don't catch ([OWASP LLM04:2025](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/); backdoors persisted through safety training in [Sleeper Agents, Hubinger et al.](https://arxiv.org/abs/2401.05566)).
- A swapped model in a public repository; the file can execute code on load (pickle: [Hugging Face](https://huggingface.co/docs/hub/security-pickle)).

### Model substitution (model supply chain)

- The developer swaps the model for an unvetted one (cheaper, faster, "someone's quantized version") and pulls a third-party artifact into the system. The same supply chain as ASI04 ([OWASP Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) / [OWASP LLM03:2025](https://genai.owasp.org/llmrisk/llm032025-supply-chain/), only for models.
- Pickle: loading a model file executes code on the machine ([Hugging Face](https://huggingface.co/docs/hub/security-pickle)). Models with malicious code have already been found on Hugging Face ([JFrog](https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/)).
- Lookalike names: a copy of a well-known model under almost the same name (like package typosquatting): [a study of typosquatting on Hugging Face](https://conf.researchr.org/details/internetware-2025/internetware-2025-research-track/42/Exploring-Typo-Squatting-Threats-in-the-Hugging-Face-Ecosystem); a fake "OpenAI" repository with malware reached 244K downloads ([InfoWorld](https://www.infoworld.com/article/4169418/malicious-hugging-face-model-masquerading-as-openai-release-hits-244k-downloads-2.html)).
- `trust_remote_code`: allows running code from the model's repository ([Hugging Face Transformers](https://huggingface.co/docs/transformers/main/en/models)).
- Even without malicious code: poisoned weights or a backdoor that ordinary tests don't catch.
- Defense: only vetted authors/organizations; pin the version and hash (a commit `revision`, [Hugging Face](https://huggingface.co/docs/transformers/main/en/models)); [safetensors](https://huggingface.co/docs/safetensors/index); `trust_remote_code` off; scan model files; an internal registry of approved models; treat a model change like a dependency change, through review.

### How much it takes

- Anthropic + UK AISI + Alan Turing Institute, Oct 2025 ([Anthropic](https://www.anthropic.com/research/small-samples-poison), [UK AISI](https://www.aisi.gov.uk/blog/examining-backdoor-data-poisoning-at-scale)).
- Models of 600M–13B; 100 documents are not enough, 250+ is reliable.
- What matters is the absolute number, not the share: a bigger model costs no more to poison.
- Caveats: a simple backdoor (gibberish on `<SUDO>`), models smaller than the flagships.

### Defense

- We don't control training → the model is not a security boundary.
- Permissions, code checks, plan + human: the backdoor fires, but there is nothing to act with.
- Models from trusted sources; safetensors instead of pickle ([Hugging Face](https://huggingface.co/docs/hub/security-pickle)).
- Your own fine-tuning: data provenance and versioning ([CycloneDX ML-BOM](https://cyclonedx.org/capabilities/mlbom/); recommended in [OWASP LLM04:2025](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)).
- Red teaming, anomaly monitoring ([OWASP LLM04:2025](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)).

Sources: [Anthropic](https://www.anthropic.com/research/small-samples-poison) · [UK AISI](https://www.aisi.gov.uk/blog/examining-backdoor-data-poisoning-at-scale) · [OWASP LLM04:2025](https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/)
