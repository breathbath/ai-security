---
title: "Foundations and threat modeling"
chapter: "1"
part: "Part I. Foundations"
---
# 1. Foundations and threat modeling

Terminology, trust boundaries, and how to find the dangerous spots in your own system: the [STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [MAESTRO](https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro) methodologies.

## Outline

### Parallels with traditional security

Almost every defense for AI agents is an adaptation of a traditional technique, but the root of the problem is new: a model has no separation between commands and data. SQL injection has [parameterized queries](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), which solve it completely; prompt injection has no such solution, and model behavior is probabilistic ([UK NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)).

| Traditional security | AI agents |
| --- | --- |
| SQL injection, XSS | Prompt injection; [indirect injection](https://arxiv.org/abs/2302.12173) = stored XSS |
| [Confused deputy](https://en.wikipedia.org/wiki/Confused_deputy_problem), least privilege | Agent with a broad token ([ASI03](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) — user's own permissions, short-lived tokens |
| "Never trust the client", backend validation | Agent as a client; permissions are checked by the tools, not by the prompt |
| Supply chain attack ([polyfill.io](https://sansec.io/research/polyfill-supply-chain-attack)) | Swapped MCP servers, [rug pull](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks), [backdoor in model weights](https://arxiv.org/abs/2401.05566) |
| CSP, output escaping | Domain allowlist for links and images in model output |
| Taint tracking | Data provenance labels ([CaMeL](https://arxiv.org/abs/2503.18813), custom scheme) |
| Fail closed | Plan check rejects the action when the check itself fails |
| Sandboxes, containers | Sandbox for coding agents |
| mTLS, signing, nonces between microservices | Securing inter-agent communication ([ASI07](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) |
| Circuit breaker, kill switch | Agent containment mechanisms |
| Social engineering | Deceiving people through an agent ([ASI09](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)) |
| Web form field validation | Strict validation of tool arguments |

### Start with the use case: general-purpose or narrow agent

How well an agent can be protected depends first on what it is for.

- A general-purpose assistant or coding agent has to handle anything: read any page, run commands, open links, use private files. All three parts of the lethal trifecta (ch. 3) are part of the product, so defenses can reduce the risk but not remove it.
- A narrow agent has a known task, so it is known in advance which data and which ways out it needs. Everything else can be removed.
- Research supports this split: the authors of the design patterns paper consider it unlikely that general-purpose agents can give reliable safety guarantees as long as they rely on current language models, while application-specific agents can be secured through system design ([Beurer-Kellner et al.](https://arxiv.org/html/2506.08837)).
- User expectations help. Someone writing to a support bot does not expect it to browse websites, open links or send data elsewhere, so removing these abilities costs almost nothing in convenience.
- Example, a support bot: no web access, no code execution; tools only for the current user's orders; links only to the company's own pages, inserted by code; no external images; critical actions confirmed by the user on a page that the server generates.
- Narrow does not mean safe by itself. A support bot still sees private data and reads text written by strangers, such as reviews, emails and order notes. It becomes defensible because its limits can be strict, not because it is small.
- Practical rule: do not take a general-purpose agent and forbid things one by one. Start from the task with no abilities at all and add only what the task needs. Where one agent would need everything, split it into several narrow ones (ch. 3).
- When a general-purpose agent is unavoidable, separate by session: private data in one, unknown content in another (ch. 9 and 13).
- Open question: how much convenience does principled protection really cost? CaMeL solves 77% of the tasks in a benchmark with provable security, against 84% for an undefended system ([Debenedetti et al.](https://arxiv.org/abs/2503.18813)). That gap is smaller than the common argument "secure means useless" suggests, but a benchmark is not everyday use.

#### What to cut in a narrow agent, and what still remains

Every restriction below is enforced by code around the model, not by the prompt.

| Way out or in | Narrow agent (support bot) | General-purpose or coding agent |
| --- | --- | --- |
| Web access | None; only internal sources | Needed for the work; allowlist and confirmations reduce the risk |
| Tools | A fixed set of the company's own tools, checked arguments | Shell, third-party tools, new ones added at any time |
| Links in the answer | Removed; the backend inserts its own | Needed, for example as sources; can only be checked |
| Images in the answer | Only those the backend inserts | Often shown; must go through a server |
| Private data | Only the current user's records | Files, mail, code, memory |
| Text from strangers | Known fields, can be labeled and quarantined | Anything: pages, repositories, documents |

A general-purpose agent is not unprotected: it has the provider's layers, a sandbox and confirmations. But these are partial, because the ways out are part of its job.

Closing the ways out of a narrow agent leaves gaps that need their own checks:

- Its own tools. A tool that sends an email or creates a ticket is a way out too. Code checks the arguments: the recipient comes from the customer record, not from the model, and free text is limited and scanned.
- The text of the answer. Without a single link the agent can still write "call this number" or "transfer the money to this account". That is social engineering in the agent's name (ASI09, ch. 3). Code compares phone numbers, email addresses, web addresses written as text and account numbers with the company's own list and removes everything else. Obfuscated forms, such as a number written in words, can slip through.
- Skewed or false content. An injection in a review can make the bot praise a product or state a wrong rule (GEO poisoning, ch. 3). Show prices, deadlines and return rules from the database, not in the model's words.
- Other users' data. If a tool returns too much, the agent will show it. The tool checks permissions on the backend (ASI03, ch. 3).
- Text the agent passes on. A ticket or summary written by the bot is read by employees and by other agents, so an injection can travel inside it. Treat it as untrusted there as well.

The difference to a general-purpose agent: here the list of gaps is short and known, so each one can get its own check in code. It is still a reduction of risk, not a guarantee.

#### Endless patching or a closed design

- A general-purpose agent can do everything, and what turns out to be dangerous is forbidden afterwards. That is a blocklist: someone finds a way around, a fix follows, then the next way around. The ChatGPT exfiltration case (ch. 5) went through several such rounds. There is no last patch, so this type of agent carries more risk.
- A narrow agent starts with nothing and gets only what it needs. That is an allowlist: an attack that needs a missing ability fails, even if nobody has thought of it yet.
- A narrow agent needs maintenance too, but mostly of a familiar kind: a bug in a tool, a gap in argument validation, a vulnerable library, a mistake in permissions. This is classic application security, with known methods and tools (ch. 11).
- The design holds only as long as nobody widens it. Every new feature enlarges the attack surface: a new tool, data source, field, output format or connected agent. A harmless-looking addition can complete the lethal trifecta, for example when a bot that already reads reviews and sees customer data also learns to send emails.

Questions to answer before each new feature of an agent:

1. What new data does the agent read, and can a stranger write to it?
2. What new private data does it see?
3. What new way out appears, including emails, tickets, links and messages to other agents?
4. Together with what the agent can already do, is the trifecta now complete? Code can check this automatically (ch. 17).
5. What is already stored that the agent will read with its new ability (memory, databases, notes, queued tasks), and could a stranger have written to it? A dormant instruction may be waiting for exactly this ability (ch. 3).
6. Which code checks the new arguments and outputs, and who confirms critical actions?
7. Do the existing attack tests still pass, and is there a new test for this feature (ch. 17)?

If question 4 is answered with yes, do not add the feature to this agent: give it to a separate narrow agent or put a check in code and a human in between. Remove abilities that are no longer used.
