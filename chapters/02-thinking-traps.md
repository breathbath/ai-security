---
title: "Thinking traps: defense anti-patterns"
chapter: "2"
part: "Part I. Foundations"
status: "In progress (draft)"
---
# 2. Thinking traps: defense anti-patterns

Patterns are proven good solutions; anti-patterns are solutions that seem to protect against everything but in practice create a false sense of security. Because of them, defense in depth gets ignored and the risks grow.

## Traps (draft list)

- "I'll move everything local, and the data is protected" (discussed below).
- "A closed, internal MCP server is therefore safe": injection comes through the data, not through the network.
- "A small model means less risk": it resists injection worse.
- "A powerful model will figure it out on its own": the model has no separation between commands and data.
- "I'll write a good system prompt, cover all of the agent's problems in it, and I'm protected": even a perfectly written prompt does not protect against all threats; it is a wish addressed to the model, not a boundary; many people think exactly this way. As one of the layers, the prompt is needed (chapter 11a).
- "We'll add an injection classifier and we're done": a probabilistic layer, not a guarantee.
- "A human confirms every action": confirmation fatigue, people click without looking.
- "A judge model will check the model": the judge can be injected too.
- "We have no valuable data": an agent with permissions means access to actions, not just to data.

## Trap: "I'll move everything local, and the data is protected"

A local model is the obvious answer to corporate data leaks and for heavily regulated industries (banking, insurance, healthcare; see chapter 19). It is one way of protecting data, not protection against everything.

**What it gives you:** data does not go to the provider; without internet access, leaking data out is much harder.

**What to keep in mind:**

1. Local models resist injection worse, and malicious instructions can be in the data itself, so permissions and checks in code are just as necessary.
2. The weights supply chain: a model from Hugging Face may contain a backdoor; the old pickle format can execute code on load; use safetensors from trusted authors.
3. An open inference server: Ollama and similar tools are often run without authentication and reachable from the network.
4. None of the provider's protective layers: no classifiers and no abuse monitoring.
5. Updating the server and the models is your own job.
6. Logs and request history are stored on your side, and they need protecting too.

A detailed review is ahead; the list of traps will keep growing.
