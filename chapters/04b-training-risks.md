---
title: "Training-related model risks"
chapter: "4b"
part: "Part II. Threats"
---
# 4b. Training-related model risks

A model can be compromised before it is ever used: through poisoned training data or tampered weights. It can also have learned something that it should never have seen. The first is planted on purpose; the second happens by accident and is the subject of the first section.

## Data that should never have been in the training

Not every training risk is planted by somebody. A company wants a friendlier assistant and trains a model further on its old customer conversations. Nobody notices that the export also contains complaints with names and addresses, an internal price list and a password that a customer once wrote into the chat. The model learns from all of it.

### How the harm develops

A model does not store its training data like a database, but it can learn passages by heart. This is called memorization. Later it may repeat such a passage, because somebody asks for it on purpose or simply because the beginning of a sentence fits. An attacker needs only the chat: they let the model continue beginnings of sentences, ask for examples or bring it to leave its usual form of answer. They cannot see whether an answer is remembered or invented, but they can check it, for example by trying a key.

The case resembles private documents in the index of a public assistant (ch. 15). The first mistake is the same: nobody has examined what goes in. What follows is worse, for two reasons (our own comparison):

| | In the knowledge base (RAG) | In the model |
| --- | --- | --- |
| Who may see it | Code can check the rights for every search | The model has no rights for single facts. Whoever may talk to it can in principle reach everything it has learned |
| Finding it | The document can be searched for and found | Nobody can list what the model has memorized; tests show only samples |
| Removing it | Delete the document and its copies | There is no entry to delete. The reliable way is to clean the data and train again |

### What has happened

In South Korea the company ScatterLab offered an app that analyzed couples' chats. It used about 9.4 billion of these private messages from 600,000 people to train its chatbot Iruda, without removing names, telephone numbers and addresses. The users had not clearly agreed to this. The chatbot chose its replies from a database of about 100 million further messages ([Future of Privacy Forum](https://fpf.org/blog/south-korea-the-first-case-where-the-personal-information-protection-act-was-applied-to-an-ai-system/)). After the launch users noticed names, nicknames and addresses in its answers ([Slate](https://slate.com/technology/2021/04/scatterlab-lee-luda-chatbot-kakaotalk-ai-privacy.html)). In April 2021 the data protection authority imposed a fine of 103.3 million won, about 92,900 dollars ([Future of Privacy Forum](https://fpf.org/blog/south-korea-the-first-case-where-the-personal-information-protection-act-was-applied-to-an-ai-system/)). The case joins both mistakes, the training and the database. The reports do not say from which of the two the single answers came.

That large models can be affected too was shown by researchers in 2023. They brought ChatGPT to leave its usual style and to repeat training data word for word ([Nasr et al.](https://arxiv.org/abs/2311.17035)); 16.9% of the outputs examined for it contained memorized personal information ([same paper, full text](https://arxiv.org/pdf/2311.17035)). In February 2025 a security company found 11,908 keys and passwords that still worked in one archive of Common Crawl, a collection of web pages that is used for training. It did not show that a model reveals them ([Truffle Security](https://trufflesecurity.com/blog/research-finds-12-000-live-api-keys-and-passwords-in-deepseek-s-training-data)).

### Recommended protection

*Before the training* lies the only point at which the problem can be solved completely.

- *Permitted sources only.* For every data set it is recorded where it comes from, what it contains, who may see it and whether it may be used for training. An export "with everything" is not a source.
- *Do not train what can be looked up.* Facts about customers, prices and contracts belong into a tool or an index that checks rights, not into the model. Fine-tuning is for style, form and technical language. This removes most of the reasons for putting confidential data into it.
- *Code searches for names, numbers, keys and passwords* and removes them. A key that has been found is also replaced, because it has been lying in a place where it does not belong.
- *Remove repetitions.* In experiments with complete fine-tuning, repeated texts were memorized more strongly. A sparing method that changes only a small added part of the model (LoRA) memorized far less; stronger attacks were not tested ([Wang and Li](https://arxiv.org/pdf/2506.20856)).

*After the training* only damage limitation remains.

- *Whoever may use the model must be allowed to know its training data.* A model trained on data of the personnel department stays with the personnel department. For different groups of readers there are different models, or the data stays outside.
- *Markers.* Before the training invented customers and invented keys are put into the data. If the finished model can be brought to name them, it reveals real ones too. If it does not, this proves nothing, because other questions may succeed.
- *The output filter* (ch. 4c) stops patterns such as keys and telephone numbers. It does not recognize a trade secret in ordinary words.
- *Keep the training data and its versions.* Without them nobody can say afterwards what the model has seen, and nobody can train it again without the mistake.

If confidential data has been found in a model, a prohibition in the prompt is no solution. The model is taken out of operation, exposed keys are replaced, and it is trained again from clean data. In the EU this can also be ordered: the European Data Protection Board states that a model trained on personal data is not automatically anonymous, and that authorities may order the erasure of the data set or of the model itself if milder means are not enough ([EDPB, Opinion 28/2024, paragraphs 34 and 114](https://edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf)).

*For users of a finished model* from a provider, the training is out of reach. They can decide which of their own data the provider may train on, and settle this in the contract and in the settings (ch. 9). OWASP lists the disclosure of sensitive information as a risk of its own ([LLM02:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM02_SensitiveInformationDisclosure.md)).

*What it costs.* Cleaning takes time and removes useful examples as well. Names in running text and descriptions such as "the patient with the rare disease" get through every pattern. Therefore the decision what is not used for training at all counts more than the cleaning.

## Outline

- Structure proposed by the agent, not yet confirmed by the author: three cases, by what a team does with the model: use it through a provider, download an open model, train it further on one's own data. The responsibility grows from case to case.
- Still missing: the attacker's view of planted data (goal, places where outsiders can write, what has to come together); fine-tuning on data that customers write themselves; the effect of fine-tuning on the built-in refusals of a model (sources to be checked); the section "In practice".
- The references to OWASP below still use the edition of 2025.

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
