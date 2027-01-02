---
title: "Thinking traps: defense anti-patterns"
chapter: "2"
part: "Part IV. Anti-patterns and thinking traps"
---
# 2. Thinking traps: defense anti-patterns

Patterns are proven good solutions; anti-patterns are solutions that seem to protect against everything but in practice create a false sense of security. Because of them, defense in depth gets ignored and the risks grow.

## Outline

### Traps

- "I'll move everything local, and the data is protected" (discussed below).
- "A closed, internal MCP server is therefore safe": injection comes through the data, not through the network.
- "A small model means less risk": it resists injection worse; in a study of 36 models, smaller ones were more often vulnerable ([Benjamin et al., 2024](https://arxiv.org/abs/2410.23308)). Open question: the effect in that study is weak, and other work suggests size does not reliably predict robustness (unverified); check before stating it in prose.
- "A powerful model will figure it out on its own": the model has no separation between commands and data; it receives one stream of text and cannot tell which part came from which source ([Microsoft, Spotlighting](https://arxiv.org/abs/2403.14720)). Behind it stands the belief that artificial intelligence is superior to people and therefore does the right thing. In an experiment, people with an AI assistant wrote less secure code and were more likely to think it was secure ([Perry et al.](https://arxiv.org/abs/2211.03622)). The anti-pattern that follows from this belief: "AI security superbrain" (ch. 12).
- "I'll write a good system prompt, cover all of the agent's problems in it, and I'm protected": even a perfectly written prompt does not protect against all threats; it is a wish addressed to the model, not a boundary: OWASP states that the system prompt should not be used as a security control ([OWASP LLM07:2025](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/)); many people think exactly this way (unverified). As one of the layers, the prompt is needed (chapter 11a).
- "We'll add an injection classifier and we're done": a probabilistic layer, not a guarantee; even the vendor of such a classifier lists vulnerability to adaptive attacks as a limitation ([Llama Prompt Guard 2 model card](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M)).
- "Every protection can be bypassed, so it is not worth the effort": the opposite of the previous trap, and just as dangerous. It is true that no filter holds against everybody; classifiers have been deceived with invisible characters and disguised topics ([Hackett et al.](https://arxiv.org/html/2504.11168v3); [Geng et al.](https://arxiv.org/html/2505.16765v2)). It does not follow that a filter is useless. It stops the simple attempts, makes the others more laborious and leaves traces that monitoring can notice. The question is not whether a barrier is perfect but what an attacker reaches after passing it, and whether the next barrier is of a different kind (ch. 4c shows this for the answers of an agent).
- "It is only a model, not a program": a downloaded model is a component from a stranger and is examined like foreign code. The package can contain code and hidden instructions, and the weights themselves cannot be read at all (ch. 4b).
- "The confidential documents are only in the training of our model, so nobody can read them": training does not hide data, it opens them. A model can repeat what it has learned, and it knows no levels of access. Whoever may use it is treated as if they could read all of its training data (ch. 4b).
- "A human confirms every action": confirmation fatigue, people click without looking ([Anthropic, "approval fatigue"](https://www.anthropic.com/engineering/claude-code-sandboxing); OWASP threat T10 "Overwhelming Human in the Loop" in [Agentic AI – Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations)).
- "A judge model will check the model": the judge can be injected too ([JudgeDeceiver, Shi et al.](https://arxiv.org/abs/2403.17710)).
- "We checked for the lethal trifecta and passed the security audit, so the topic is closed": an audit describes the system on the day it was done. The trifecta is a property of the whole system at a given moment and can close later without any change to the agent itself, for example when a colleague connects a new agent that has access to private data. Security monitoring is a continuous activity in classic IT as well ([NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final)); what to watch for in agents: ch. 17.
- "Nobody knows which tools our agent has and how it works inside": what is unknown is not thereby protected. NIST demands that security does not depend on the secrecy of the implementation ([NIST SP 800-123](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-123.pdf)), and an agent can be asked about its construction. The design assumes that tools, instructions and thresholds are already known (ch. 4c).
- "I am only adding a line to the configuration": the line for a local MCP server downloads a program and runs it with the user's own rights. It deserves the same caution as any foreign program (ASI04, ch. 3).
- "This harness works so well for programming, it will work well in production too": the two are different questions, whether a tool does its work well and whether it is safe in this place. This trap leads to the anti-pattern "dev harness in prod" and is explained there (ch. 12).
- "The extra tools do no harm, we may need them later": a tool that nobody uses is still offered to the model, and an injection can call it ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/); ch. 12, "dev harness in prod").
- "The agents rebelled": a story about a machine with a will of its own hides the failure that can be repaired. The EIM1 incident at OpenAI (December 2026) was widely covered as agents going rogue ([Futurism](https://futurism.com/artificial-intelligence/story-openai-going-rogue-daughter-bologna)). According to OpenAI's updated report, an employee had deliberately removed the monitoring and built an unauthorized network bridge, and there was no sign that the model broke out on its own ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). The opposite shortcut, "it was only the human", is wrong too: the agents did choose some goals themselves (ch. 4a). Questions that lead to a repair: who could change the safeguards, what permissions did the agents have, which control should have stopped this, and who was alerted? None of them depends on whether a model has intentions or consciousness.
- "Our documents are only in the index as vectors, so nobody can read them": some take the conversion into numbers for a kind of encryption. It is none. A large part of the text can be recovered from the vectors ([LLM09:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM09_VectorAndEmbeddingWeaknesses.md)), and nobody even has to do that, because the agent hands out the content in answer to ordinary questions. The documents are more open than before, not less (ch. 15).
- "We have no valuable data": an agent with permissions means access to actions, not just to data ([OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).

### Trap: "I'll move everything local, and the data is protected"

A local model is the obvious answer to corporate data leaks and for heavily regulated industries (banking, insurance, healthcare; see chapter 19). It is one way of protecting data, not protection against everything.

**What it gives you:** data does not go to the provider; without internet access, leaking data out is much harder.

**What to keep in mind:**

1. Local models resist injection worse (smaller models were more often vulnerable in [Benjamin et al., 2024](https://arxiv.org/abs/2410.23308)), and malicious instructions can be in the data itself, so permissions and checks in code are just as necessary.
2. The weights supply chain: a model from Hugging Face may contain a backdoor ([JFrog](https://jfrog.com/blog/data-scientists-targeted-by-malicious-hugging-face-ml-models-with-silent-backdoor/)); the old pickle format can execute code on load ([Hugging Face, Pickle Scanning](https://huggingface.co/docs/hub/security-pickle)); use [safetensors](https://huggingface.co/docs/safetensors/index) from trusted authors.
3. An open inference server: Ollama and similar tools are often run without authentication and reachable from the network ([Cisco: over 1,100 exposed Ollama servers](https://blogs.cisco.com/security/detecting-exposed-llm-servers-shodan-case-study-on-ollama)).
4. None of the provider's protective layers: no classifiers and no abuse monitoring (for what a provider runs, see for example [Azure abuse monitoring](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/concepts/abuse-monitoring)).
5. Updating the server and the models is your own job.
6. Logs and request history are stored on your side, and they need protecting too.
