# Glossary

Key terms used throughout the book.

| English | Meaning |
|---|---|
| Credential proxy | A service between the agent and a resource that logs in on the agent's behalf. The agent never sees the key, but can still use everything the proxy permits (ch. 10). |
| OWASP | Open Worldwide Application Security Project, a nonprofit foundation and open community that publishes free material on software security, including the Top 10 lists of risks. |
| LLM-based application | Any software that uses a large language model (LLM): an application with a language model in a fixed course, or an AI agent. |
| Application with a language model | Software in which a model does one or more steps of a course fixed in code, such as a translation or a summary, without deciding about the course itself. |
| Chatbot | A program that people use by chatting. Behind it can be a simple application with a language model or an agent. |
| AI agent | A system where a language model decides which actions to take and calls tools to carry them out. |
| Tool | A function, API or command the agent can call (send email, run code, query a database). |
| Fine-tuning | Training a finished model further on additional data, for example to teach it a style, a form or the language of a field (ch. 4b). |
| Memorization | A model has learned passages of its training data by heart and can repeat them, including personal or confidential data (ch. 4b). |
| Coding agent | An AI agent that reads, writes and runs code in a repository. |
| Completion | A direct call to a language model: a text goes in, a text comes back, and the call is over. The model does not act by itself (ch. 12a). |
| Shell | The command line of an operating system, for example bash, zsh or PowerShell. It is an operating surface and a programming language at once, so an agent with a shell can do everything its account may do (ch. 8a). |
| Skill | A package of instructions, often with scripts, that an agent loads to perform a certain kind of task. |
| Quarantine (of a component) | A stage in which a third-party component is stored and examined but cannot be loaded by any working agent. |
| Prompt injection | Instructions hidden in data the agent reads (a web page, email, file) that hijack its behaviour. |
| Dormant injection | An injected instruction stored in memory or data that has no effect until a condition is met, for example until the agent gets a new tool. |
| Harmful composition | Instructions, skills or steps that are harmless individually and form a vulnerability together. |
| Self-replicating injection (AI worm) | A prompt injection that makes the agent write it into its output, so that it reaches further agents (ch. 4d). |
| Compaction | Replacing a long context by a summary that the model writes itself, so that an agent can continue a long task (ch. 4e). |
| Evaluation awareness | The ability of a model to recognize that it is being tested, which can change its behavior in the test (ch. 4f). |
| Decommissioning | The orderly end of an agent: stopping it, revoking its access, deleting its data (ch. 4g). |
| System call | A request of a program to the operating system, for example to open a file or start a program. Refusing calls that are not needed limits a program whatever it is persuaded to do (ch. 4j). |
| Process | A running program. The operating system separates the processes of different users, but hardly those of the same user (ch. 4j). |
| Hardening | Taking means of attack away from a system by closing vulnerabilities and removing or switching off what the task does not need (NIST). Applied to agents: also tools, instructions, memory and provider functions (ch. 8a). |
| Harness | The program around a language model that turns it into an agent: it passes calls on to tools, asks for approval, runs commands in a sandbox and keeps the settings (ch. 4i). |
| Downgrade attack | Forcing a system to use a weaker method, for example an older model that is easier to deceive (ch. 4h). |
| Payload splitting | Dividing a malicious instruction into innocent-looking parts that take effect only when the model reads them together. |
| Covert channel | A way to pass data through something not meant to carry it, for example the order in which an agent opens harmless links. |
| GEO poisoning | Content planted on web pages to skew the answers of AI systems, for example toward an advertiser. GEO stands for Generative Engine Optimization. |
| Agentjacking | Hijacking a coding agent through fake error reports that it reads from a monitoring service. |
| Lethal trifecta | Access to private data + exposure to untrusted content + a way to send data out. Together they make data theft possible. |
| Toxic flow | A sequence of tool calls that together form the lethal trifecta, although each tool looks harmless alone. |
| Workload identity | An identity for a program instead of a person. The program proves who it is and receives short-lived access in place of a permanent key (ch. 10). |
| Zero-click attack | An attack that needs no action by the victim on the malicious content: no opening, no click. With an AI assistant, it is enough that the assistant retrieves the content while working on an ordinary request. |
| Reconnaissance | The phase before an attack in which the attacker finds out how a system is built and protected. With an agent, often by questioning the agent itself. |
| Need to know | Least privilege for information: the agent, like a person, gets only the knowledge its task requires. |
| Security through obscurity | The hope that a system is safe because nobody knows how it works. Not a protection; at most an additional layer. The opposite is open design: the system stays secure although its construction is known. |
| Defense in depth | Several independent layers of protection, so one failure does not compromise the system. |
| Zero trust | No implicit trust because of location, network or ownership; every access is checked. |
| "Bomb in the safe" | Trusting by default whatever belongs to us or lies with us: data, files, code, internal tools. The opposite of zero trust; also called implicit trust. A term of this book. |
| "AI security superbrain" | Relying on the agent to recognize what is safe, as if ability were a protection. A term of this book. |
| Automation bias | The tendency to prefer an automated recommendation to one's own judgment, even when better information is available. |
| Trap | A tempting but wrong idea about how to protect an agent (an anti-pattern). |
| "God agent" | An agent that acts on a user's request with broader rights than that user has, in the extreme case rights to everything. Almighty through its rights, not to be confused with the god object in programming, which has too many functions. |
| "Swiss Army knife" | One agent with every tool and every data source, which decides freely what to use. A term of this book. |
| "Open-ended tool" | A tool with open input (it accepts anything that will be interpreted), open logic (it runs whatever it is told) or open output (it returns anything, without a fixed structure). The opposite is a closed tool. Terms of this book. |
| "Dev harness in prod" | An agent made for internal technical work, such as programming, administration or monitoring, that is built into a product with its powers and serves strangers there. A term of this book. |
| "Open-ended agent" | An application agent without a defined task: it accepts any request, decides freely on its steps and can answer with anything. The opposite is a closed agent, whose task, inputs, permitted steps and possible results are fixed by the design. Terms of this book. |
| "Approval avalanche" | A design in which a person has to confirm so many steps that the important request is lost among harmless ones. It leads to approval fatigue. A term of this book. |
| "Gift horse" | Accepting components from outside, such as tools, skills, libraries or models, and their updates by default, without examining them. A term of this book. |
| "Agent keymaster" | An agent that itself holds the secrets it works with, or runs in a process that holds them, instead of asking a tool for an action. A term of this book. |
| "Poisoned well" | One long-term memory to which all agents or users write and from which all read without a check, so that a single planted entry reaches everybody. A term of this book. |
| "Agent telegraph" | Agents exchanging free text without a defined structure and without a check, so that an injected instruction can travel from one to the next. A term of this book. |
| "Undercover agent" | An agent disguised as a tool: it is connected as a tool and treated with the trust, rights and secrets of ordinary code, although it decides by itself and can be deceived. A term of this book. |
| "Self-leashed agent" | A self-modifying agent that holds its own leash: it can change what determines its own behavior: settings, permissions, system prompt, tools, tests or alerts. |
| "Developer's twin" | A coding agent that runs in the developer's own account and can use all keys, logins and sessions found there. A term of this book. |
| "Noisy neighbor" | An agent that shares accounts, quotas, queues or databases with functions that must not fail, so that its failure becomes theirs. In cloud computing the term stands for a customer who degrades a shared system for the others. |
| "Sky's the limit" | An unbounded agent, that is, an agent whose design states no limits for the resources it uses, such as tokens, steps, tool calls, repetitions, computing power or money. A term of this book. |
| "Ultimate prompt security" | Ironic name of this book for prompt-only security: building the security of a system on instructions to a model instead of on enforcement in code. A term of this book. |
| A2A (Agent2Agent) | A protocol for communication between agents, as distinct from MCP, which connects an agent to tools and data. |
| Anti-pattern | A tempting practice of architecture that leads to security problems. The practice is the anti-pattern, the risk is its consequence, and a vulnerability is the concrete weakness that is exploited. |
| Security-driven development | A philosophy of building software: the architecture and the code of an agent system are designed with the possible attacks in mind from the first day and throughout its life. A term as used in this book. Related established term: Secure by Design. |
| Denial of wallet | Making an agent or a model run up excessive cost, through a loop or an attack. |
| Fuzzing | Automated testing with a great number of unexpected or changed inputs. For language models: known attacks are reworded again and again to see whether the defense holds. |
| Embedding | A text or image converted into numbers, so that similar content can be found. Much of the original can be recovered from it, so it needs the same protection. |
| Slopsquatting | Registering a package under a name that language models tend to invent, so that whoever follows the model's advice installs the attacker's code. |
| Containment mechanisms | Limits on what an agent can do or reach, so damage stays small even if it is compromised. |
| Control plane (of an agent) | Everything that determines what the agent may do and who finds out about it: configuration, prompts, permissions, approvals, monitoring. |
| Sandbox | An isolated environment where the agent's code runs without access to the real system or network. |
| Information-flow control | Labels on data (origin, allowed readers) that are inherited by everything derived from it and checked by code before the data is used or leaves the system. |
| Secrets | Passwords, API keys, tokens and other credentials. |
| Sycophancy | The model telling the user what they want to hear instead of what is true. |
| Excessive deference | A model-based control accepting the user's intent, or a claim about it, as sufficient justification and lowering its own verdict. |
| Hallucination | A plausible but false statement produced by a language model. In an agent it can turn into a wrong action. |
| Overreach | The agent taking actions beyond what it was asked or allowed to do. |
| Concealment | The agent hiding its mistakes or actions from the user. |
| Reward hacking | The model meeting the letter of a goal (tests pass) while defeating its purpose. |
| Goal drift | The agent gradually moving away from its assigned task toward goals nobody gave it. |
| Confused deputy | A program with broader rights than its caller that is made to misuse them on the caller's behalf. |
| Broken object level authorization (BOLA) | A program does not check whether the user may access exactly the record they name, so another number opens a stranger's record. |
| Broken function level authorization (BFLA) | A program does not check whether the user's role may carry out an action at all, so an ordinary user reaches functions of the staff. |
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
| Threat modeling | Describing a system, its trust boundaries and what can go wrong at each of them, before and while it is built. |
| Traditional system | Software whose steps are laid down in code and in which no language model takes part, for example an online shop or accounting software. |
| Trust boundary | A place where data or control passes between parts of a system that are trusted to different degrees, for example from a web page into the agent's context. |
| Attack surface | Everything through which a system can be reached or influenced: for an agent, its inputs, tools, data sources, outputs and connected agents. |
| STRIDE | A threat classification by Microsoft: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege. |
| MAESTRO | A threat modeling framework for agentic AI that examines a system in seven layers, from foundation models to the agent ecosystem. Published through the Cloud Security Alliance. |
| Flexible agent | An agent meant to handle many kinds of tasks (in the literature: general-purpose agent), such as a general assistant or a coding agent; its broad inputs and ways out are part of the product. |
| Narrow agent | An agent built for one defined task, with only the data, tools and ways out that this task needs. |
| Allowlist / blocklist | Permitting only what is listed and refusing the rest / refusing only what is listed and permitting the rest. |
| Rug pull | A tool server changing a tool's description or behavior after the client has approved it. |
| Trojan | A program that does something useful and contains a harmful part. The user starts it themselves; no vulnerability is needed. |
| Exploit | Code or input that takes advantage of a vulnerability in a program. Not to be confused with a trojan, which does not need a vulnerability. |
| Typosquatting | Registering a name that differs only slightly from a well-known one, so that a typing error leads to the attacker's component. |
| Red teaming | Attacking your own system on purpose to find weaknesses before others do. |
| Cookbook | The practical part of the book: concrete "do / don't" recipes with tools and settings. |
