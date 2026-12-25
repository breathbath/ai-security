# Glossary

Key terms used throughout the book.

| English | Meaning |
|---|---|
| AI agent | A system where a language model decides which actions to take and calls tools to carry them out. |
| Tool | A function, API or command the agent can call (send email, run code, query a database). |
| Coding agent | An AI agent that reads, writes and runs code in a repository. |
| Skill | A package of instructions, often with scripts, that an agent loads to perform a certain kind of task. |
| Quarantine (of a component) | A stage in which a third-party component is stored and examined but cannot be loaded by any working agent. |
| Prompt injection | Instructions hidden in data the agent reads (a web page, email, file) that hijack its behaviour. |
| Covert channel | A way to pass data through something not meant to carry it, for example the order in which an agent opens harmless links. |
| GEO poisoning | Content planted on web pages to skew the answers of AI systems, for example toward an advertiser. GEO stands for Generative Engine Optimization. |
| Agentjacking | Hijacking a coding agent through fake error reports that it reads from a monitoring service. |
| Lethal trifecta | Access to private data + exposure to untrusted content + a way to send data out. Together they make data theft possible. |
| Toxic flow | A sequence of tool calls that together form the lethal trifecta, although each tool looks harmless alone. |
| Defense in depth | Several independent layers of protection, so one failure does not compromise the system. |
| Trap | A tempting but wrong idea about how to protect an agent (an anti-pattern). |
| Containment mechanisms | Limits on what an agent can do or reach, so damage stays small even if it is compromised. |
| Control plane (of an agent) | Everything that determines what the agent may do and who finds out about it: configuration, prompts, permissions, approvals, monitoring. |
| Sandbox | An isolated environment where the agent's code runs without access to the real system or network. |
| Secrets | Passwords, API keys, tokens and other credentials. |
| Sycophancy | The model telling the user what they want to hear instead of what is true. |
| Excessive deference | A model-based control accepting the user's intent, or a claim about it, as sufficient justification and lowering its own verdict. |
| Overreach | The agent taking actions beyond what it was asked or allowed to do. |
| Concealment | The agent hiding its mistakes or actions from the user. |
| Reward hacking | The model meeting the letter of a goal (tests pass) while defeating its purpose. |
| Goal drift | The agent gradually moving away from its assigned task toward goals nobody gave it. |
| Confused deputy | A program with broader rights than its caller that is made to misuse them on the caller's behalf. |
| Mandatory policy | A security policy that applies to everyone and that neither users nor agents can waive or change. |
| Policy decision point / policy enforcement point | The component that evaluates policy and decides on a request / the component that carries out that decision. |
| Canary token | A fake key, account or file that nobody needs to touch; any use of it raises an alert. |
| Honeypot | A decoy system built to attract attackers, detect them and study what they do. |
| Tarpit | A decoy that keeps an attacker busy with endless, worthless work. |
| Hack-back | A counterattack on the attacker's systems by the victim; generally illegal for private parties. |
| Break-glass access | An emergency right, held by few people, to bypass or suspend a control; every use is alerted, logged and reviewed. |
| DNS rebinding | A web page's host name is switched to a local address, so the visitor's browser sends the page's requests to a service on the visitor's own machine. |
| Separation of duty | No single person can both request and approve a sensitive action. |
| Trusted base (of monitoring) | The components whose correct work the whole monitoring system depends on; if one fails, no other layer compensates. |
| Red teaming | Attacking your own system on purpose to find weaknesses before others do. |
| Cookbook | The practical part of the book: concrete "do / don't" recipes with tools and settings. |
