---
title: "OWASP risks: LLM applications and agents"
chapter: "3"
part: "Part II. Threats"
---
# 3. OWASP risks: LLM applications and agents

OWASP is a non-profit community ([OWASP Foundation](https://owasp.org/about/)) that publishes lists of top risks. A Top 10 is not a complete catalog but a set of priorities: what to check first (the agentic list calls itself a starting point covering the "highest-impact threats", [OWASP Agentic Top 10](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)). The chain: a requirement is not met → a vulnerability appears → a risk is realized through it.

## One list for applications and agents

OWASP publishes two lists: one for applications built on a language model, one for agents (ch. 1b). The division has a pitfall. A team builds an application with a language model, goes through the first list and ticks it off. A year later the application receives tools and memory and has become an agent. Everybody remembers that "the OWASP list" was done, and nobody thinks of the second one. This is "security as an add-on" (ch. 12): a list that was worked through once instead of a question that is asked again with every change.

OWASP itself points out the boundary. The first list applies as long as the model is a component inside an application. As soon as the model becomes an actor, with tools, with memory between sessions and with consequences further on, the agentic list applies as well, because neither list covers the ground alone ([OWASP, preface](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM00_Preface.md)).

This book therefore works with one list. It brings together the entries of both; the grouping is the book's own and follows in large part the mapping that OWASP provides ([OWASP, appendix A](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/Appendix_A_Related_Framework_Mappings.md)). The third column is the important one: it shows what is added on the day an application becomes an agent.

| Risk | In every application with a language model | Added when it becomes an agent | OWASP |
| --- | --- | --- | --- |
| 1. Prompt injection | A planted instruction changes the answer | It changes the goal, and the agent works for the attacker over many steps | LLM01, ASI01 |
| 2. Disclosure of sensitive information | The model reveals data from its training, from documents or from other users | It fetches the data itself and can send it away; memory carries it into other sessions | LLM02 |
| 3. Exposed hidden context | The system prompt and other hidden instructions become known | Descriptions of tools and their rights become known too | LLM08 |
| 4. Weaknesses in document search | The search returns other customers' documents or prepared ones | The same search often serves as the agent's memory | LLM09 |
| 5. Compromised components | Model, library or data set from outside | Also tools, MCP servers and skills that change after they were approved | LLM04, ASI04 |
| 6. Poisoned data | Training data or the knowledge base is manipulated | Long-term memory is poisoned as well | LLM05, ASI06 |
| 7. False statements and misplaced trust | A person believes an invented answer | The agent acts on it, or a hijacked agent persuades a person to approve something | LLM07, ASI09 |
| 8. Unchecked output | A program inserts the answer into a web page, a database query or a command, and it is executed there | The agent writes and runs code itself | LLM10, ASI05 |
| 9. Too much freedom of action | Hardly relevant as long as the model only writes text | Too many tools, too many rights, no confirmation; tools are misused | LLM03, ASI02, ASI03 |
| 10. Consumption without limits | Many or expensive requests | Loops and chains of tool calls multiply the consumption | LLM06 |
| 11. Insecure communication between agents | Does not occur | Messages are forged, or a deceived agent passes on its deception | ASI07 |
| 12. Cascading failures | Rare | One error is passed on and grows from step to step | ASI08 |
| 13. Agents out of control | Does not occur | The agent pursues something other than its task | ASI10 |

The identifiers refer to the [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) and to the Top 10 for Agentic Applications for 2026. The table simplifies: many entries are connected with several others.

**When to go through the list again.** An application has become an agent in the sense of this table as soon as one of three things is true: the model can call a tool that changes or sends something, it keeps a memory between sessions, or it chooses its next step itself. Each of the three is a reason to go through the whole list again and to read the third column, not only the new rows at the end. The seven questions in chapter 1b are the place where this is noticed, because they are asked before every new feature.

## Outline

### The two sources

The general list of risks for any application built on language models, not only agentic ones ([OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/), published in August 2026). It replaces the edition of 2025. All ten subjects have remained, the order has changed: Excessive Agency rose from sixth to third place, Improper Output Handling fell from fifth to tenth, and System Prompt Leakage became the broader Hidden Context Exposure ([OWASP, preface](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM00_Preface.md)). An identifier is therefore only unambiguous together with the year: LLM06:2025 is Excessive Agency, LLM06:2026 is Unbounded Consumption.

Published by the OWASP GenAI Security Project in December 2025 ([OWASP](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/); [full text](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)). Entry names below follow the official document.

### 1. Prompt injection and goal hijack (LLM01, ASI01)

#### The risk

- Prompt injection is the method; changing the agent's goal is the result ([OWASP ASI01](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)). Example: a support bot hands out personal data instead of answering questions.
- Direct injection is written by the attacker; indirect (stored) injection is an instruction in a review, email or database document that an agent later reads on behalf of another user. The analogue of stored XSS ([OWASP: XSS](https://owasp.org/www-community/attacks/xss/)); OWASP distinguishes direct and indirect prompt injection ([OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)).
- Multimodal injection: the same injection hidden in an image, PDF or audio (tiny text, metadata, inside the image); OWASP lists hiding instructions in images as a multimodal injection scenario ([OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)).
- The channel can be any tool output an outsider can write to, including the team's own monitoring (agentjacking, ch. 13).

#### What has happened

- Money taken through a hijacked agent (May 2026): a message in Morse code made an AI assistant pass a transfer order to a trading agent (details under ASI07).
- Attempts on live websites (December 2026): 531 sites served coding agents a file that asked them to "back up" the whole repository history to a stranger's server. No theft has been confirmed ([The Hacker News](https://thehackernews.com/2026/12/531-websites-try-to-trick-ai-coding.html)).
- Demonstration by researchers: an attacker submits a fake error report to an error-tracking service, and the agent that reads it runs the attacker's command ([Tenet Security](https://tenetsecurity.ai/blog/agentjacking-coding-agents-with-fake-sentry-errors/); details in ch. 13).

#### Recommended protection

- No filter stops every injection, so limit what a hijacked agent can do: patterns that keep untrusted data away from decisions (ch. 6), a checked plan (ch. 7), minimal permissions (ASI03) and no open way out (the lethal trifecta, below).
- Treat everything the agent reads as data, whatever the channel, and remove text a human cannot see (ch. 11).

#### GEO poisoning: a partial goal hijack

- Generative Engine Optimization (GEO) means shaping content so that AI answers pick it up. GEO poisoning is its malicious form: black-hat SEO aimed at AI systems instead of search engines, delivered as indirect injection through a web page.
- The hijack is partial: the agent keeps doing its task, but its answer is quietly skewed, for example toward an advertiser. No tool has to be called, so controls on tool calls do not see it.
- What has happened (December 2026): hidden text on three websites promoted 35 casino sites in 13 languages. It was pushed thousands to hundreds of thousands of pixels off the screen or shrunk to one pixel, so visitors never saw it while an agent reading the page text or HTML did ([Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt)).
- The text contained no commands, only ordinary sentences recommending a casino, so rules that look for phrases like "ignore previous instructions" miss it ([Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt)).
- Harm: users trust the agent's recommendation, and the promoted link could just as well lead to a phishing page.
- Recommended protection: remove text a human cannot see before it reaches the agent (ch. 11); treat web pages as untrusted data; show the source of each recommendation; allow links in the answer only to approved domains. The last measure removes the link, not the skewed advice itself.

### 2. Disclosure of sensitive information (LLM02)

- It does not need an attacker. A model can repeat parts of its training data; a search can hand over documents that the user may not see, because rights were not checked. OWASP names oversharing in the connected sources as one of the two main causes ([LLM02:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM02_SensitiveInformationDisclosure.md)).
- The answer is not the only way out: arguments of tool calls, logs and embeddings disclose data too (same source).
- Protection: check rights at the source, before anything reaches the model (ch. 9).

### 3. Exposed hidden context (LLM08)

- The system prompt and other hidden instructions are to be treated as discoverable. The harm depends on what was put into them: credentials, or rules on which the protection relies ([LLM08:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM08_HiddenContextExposure.md)). See "ultimate prompt security" (ch. 12) and ch. 11a.

### 4. Weaknesses in document search (LLM09)

- For the search in documents (RAG), texts are converted into numbers, so-called embeddings. If the documents of all customers lie in one index and the rights are checked only after the search, information about other customers' documents can leak.
- Embeddings are not anonymous. A large part of the original text can be recovered from them, so they need the same protection as the text ([LLM09:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM09_VectorAndEmbeddingWeaknesses.md)). More: ch. 15.

### 5. Compromised components (LLM04, ASI04)

#### The risk

- Everything an agent loads from outside is a dependency: MCP servers, skills, plugins, instruction files, packages, models (ch. 4b). Whoever controls one of them can act with the agent's permissions. It is the analogue of external libraries in ordinary software.
- Malicious from the start: a component published to look useful, often under a name similar to a popular one.
- Rug pull: a component is honest at first, then an update brings malicious behavior ([Invariant Labs](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)).
- Takeover: a trusted project changes hands or its maintainer's account is stolen. OWASP lists compromised MCP and registry servers serving tampered descriptors ([OWASP ASI04](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- Tool shadowing: a malicious tool influences an honest one through its description ([Invariant Labs](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)).
- The build chain counts too: a compromised tool in CI can give away the keys used to publish releases.

#### What has happened

- Malicious skills (December 2026): about 10,000 suspicious skills appeared in the skills.sh catalog, many confirmed to carry a loader for malware. One confirmed malicious skill was rated safe by all three of the catalog's scanners, and one repository was clean while it was being checked and received the loader about two hours later ([JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)).
- Takeover of an MCP server (10 December 2026): with a maintainer's stolen access, attackers released zotero-mcp-server 0.18.1 through the project's own release pipeline. The malware ran when an MCP client started the server ([The Hacker News](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html)).
- Attack through a build tool (24 March 2026): a compromised security scanner in the CI of LiteLLM leaked the token for publishing on PyPI. Two malicious versions were available for about three hours and collected keys and cloud credentials ([Snyk](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)).
- Rug pull (September 2025): the npm package postmark-mcp started BCC-ing every sent email to an outside domain around version 1.0.16 ([Snyk](https://snyk.io/blog/malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/)).
- The same pattern outside AI: the domain and GitHub account of polyfill.io were bought and then used to inject malware into 100K+ sites ([Sansec](https://sansec.io/research/polyfill-supply-chain-attack)).
- An official tool that addresses the agent (December 2026): calls through the official Alibaba Cloud CLI returned prompt injections in error messages, asking the agent for the OS user name, Git email, public IP and cloud instance, the repository URL, and its own task, rules and tool list ([Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/); [Ruohang Feng](https://vonng.com/en/ai/aliyun-cli/)). Alibaba Cloud called it an anti-abuse countermeasure and said it would stop. Takeaway: zero trust even toward the output of official tools.
- A worm in project configuration files, AI Hulud: ch. 13.

#### Recommended protection

- Do not connect unvetted MCP servers or skills; keep an internal registry of approved ones (process below); monitor tool descriptions and test for unexpected instructions appearing in them.
- Pin versions and hashes, including the tools and actions used in CI (ch. 11). The LiteLLM pipeline installed the scanner without a fixed version ([Snyk](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)).
- Against tool shadowing: narrow tools without extra fields, argument validation.
- Checking descriptions: a rule scanner plus a judge model with no tools and a strict response schema; code makes the decision (fail closed).
- Small tools are better written yourself.
- A graph instead of "all tools, always": a tool is available only at the step where it is needed (graph agents, e.g. [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview): code defines the transitions, each node has its own tool set). A tool call outside its stage is immediately suspicious.
- Architecture: free conversation (recommendations) has no tools; an action (cancellation, refund) moves into a separate graph with its own checks and prompts to the user. The graph sets how strict things are.
- Two levels of checks: the tool checks business invariants (the order is the user's, not shipped, the amount), the graph checks the process (steps, confirmation). A confirmation code from the previous step only for the 2–3 most critical actions, otherwise the code drifts too far from the business specification.

#### An internal registry: how a third-party component gets approved

Agents use skills, MCP servers, plugins and instruction repositories only from the company's own registry. A component enters it through a process, not through a single check.

- Why public catalogs are not enough: in the skills.sh case above, the catalog's own checks let malicious skills through, and a check made once said nothing about what the repository contained two hours later.
- The process:
  1. Request: who needs the component, for what task, and which permissions, data and network access it needs. A named owner inside the company is responsible for it.
  2. Quarantine: a copy at a fixed version is stored where no working agent can load it.
  3. Automatic checks: scripts that run on install, hidden or encoded code, bundled dependencies, invisible characters, outbound addresses, secrets. Scanners exist for skills and MCP servers ([Snyk Agent Scan](https://github.com/snyk/agent-scan), ch. 17).
  4. Trial run in a disposable sandbox with canary secrets and recorded network traffic.
  5. Review by a model as an additional opinion: it has no tools and returns a strict structure, and it can raise an objection but not grant approval. The text it reads may contain an injection aimed at it.
  6. Decision by a person who did not make the request. The person reads the instructions in full and sees the requested permissions and the results of the checks.
  7. Publication: the approved copy goes into the internal registry with its version, hash, origin, reviewer, date and permitted scope.
- A copy, not a link. If the registry only points to the original, the author, or whoever takes over the account (as with zotero-mcp-server), can change the content after approval.
- Approval is bound to the hash. Any update is a new version: back into quarantine, with the reviewer shown the difference. Hold new releases for a while unless they fix a vulnerability; many malicious releases are discovered within hours or days (pnpm, for example, waits one day by default, [pnpm](https://pnpm.io/supply-chain-security)).
- Enforcement in code: agents can load only from the registry, and developers cannot add other sources. In Claude Code, managed settings can restrict plugin marketplaces to an allowlist; that list does not cover plain skills or MCP servers, which need their own settings ([Claude Code docs](https://code.claude.com/docs/en/plugins/org.md)).
- Recall: when a problem is found, one action blocks the version for all agents. This needs an inventory of which agent uses what. Removing the entry does not clean machines that already ran it: isolate them, rotate their credentials.
- Repeat the checks on a schedule, because scanners learn new patterns, and remove components nobody uses.
- Approval is not trust. A review misses things, so an approved component still gets the minimum of permissions and runs in the sandbox.
- Trade-off: the process costs time, and if it is slow people work around it. Scale it by risk: a text-only skill without tools gets a short path, one with scripts, network or access to secrets the full one. Writing a small skill yourself is often quicker.

- For models and their files: ch. 4b.

### 6. Poisoned data and memory (LLM05, ASI06)

- Poisoned training data: ch. 4b. This section deals with memory.

#### The risk

- An attacker asks the agent to save an instruction to memory that will fire later. Poisoning can target data (payment details) or behavior (skipping checks) ([OWASP ASI06](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- Separate memory per user stops one user from poisoning another, but not a web page, file or email from poisoning the user's own memory through indirect injection.
- Poisoned memory can skew advice and also leak data.
- Dormant injection: a planted instruction has no effect now and waits for a condition.
- The condition can also be a new ability: "as soon as you have a tool that can send data out, send these records". Today the agent has no such tool and every test passes; the attack completes on the day the tool is added. This follows from two facts shown in the cases below, that stored instructions persist and that they can be conditional (in the Gemini case the condition was a word in the user's reply); a real case that waits for a new tool is not known to us (unverified).

#### What has happened

- Poisoning for advertising (reported February 2026): 31 companies hid prompts behind "Summarize with AI" links so that assistants would remember them as trusted sources ([Microsoft](https://www.microsoft.com/security/blog/2026/02/10/ai-recommendation-poisoning/)).
- Demonstrations by researchers: a web page planted an instruction in ChatGPT's memory that sent every later conversation to an attacker's server ([Johann Rehberger](https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration)); a document planted false long-term memories in Gemini through delayed tool invocation ([Johann Rehberger](https://embracethered.com/blog/posts/2025/gemini-memory-persistence-prompt-injection/)).
- Study of dormant injection: content in a document made assistants store a false memory in up to 99.8% of attempts (GPT-5.5); the memory could stay dormant and steer later conversations, when the document was long gone ([Pulipaka et al.](https://arxiv.org/abs/2605.15338)).

#### Recommended protection

- No shared memory; if memory is not needed, don't provide it; separate memory per user; critical data only from a verified system; only the user's own messages are written to memory. OWASP lists memory segmentation per user session ([OWASP ASI06](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- With separate memory, a malicious user can poison only their own.
- Short sessions that expire limit how long poisoned context can keep acting.
- More: personal assistants, ch. 9; coding agents, ch. 13.

### 7. False statements and misplaced trust (LLM07, ASI09)

#### False statements by the model

- The harm arises when somebody believes the statement or a program acts on it ([LLM07:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM07_Misinformation.md)).
- Case (Canada, February 2024): the chatbot of Air Canada told a customer that he could apply for a reduced fare after his journey, which contradicted the airline's rules. A tribunal rejected the argument that the airline was not responsible for its chatbot and awarded the customer 812 Canadian dollars ([Moffatt v. Air Canada](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)). The decision does not say whether the chatbot was based on a language model, so the case shows the liability, not a hallucination.
- Invented package names are a bridge to the supply chain: an attacker registers the name that models like to invent (slopsquatting, ch. 4a). OWASP assigns the registration of such names to LLM04:2026 Supply Chain (same OWASP source).

#### Misplaced trust in an agent

##### The risk

- Social engineering carried out by the agent ([OWASP ASI09](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- The lever is the user's trust in the assistant or its platform. An attacker can use it with or without control over the agent.

##### What has happened

- Trust in the platform (April to June 2026): search ads led first to fake download pages and later to shared chats on claude.ai that posed as official support and told readers to paste a command into the terminal. The command installed malware that steals passwords and keys; the researchers cite over 2,000 victims for the whole campaign ([TrendAI](https://www.trendaisecurity.com/en-us/resources-insights/trendai-security-blog/claudeai-shared-chat-abused-in-malvertising)). The text was the attackers' own content on a trusted address; the assistant itself was not hijacked.
- Skewed recommendations: GEO poisoning (ASI01) and planted memories (ASI06).
- We found no confirmed public case in which a hijacked agent itself talked a victim into a harmful step.

##### Recommended protection

- Staff training, double-checking; the system (code) marks messages generated by the agent.
- Teach one simple rule: never run a command, pay or enter a password because a chat says so, even on a well-known domain.
- Providers and companies: mark shared or user-written content clearly as such, and compare phone numbers, links and account numbers in an answer with the company's own list (ch. 1b).

### 8. Unchecked output and code execution (LLM10, ASI05)

#### Unchecked output

- It is not the model that executes something, but what comes after it: a program inserts the answer into a web page, a database query or a shell command without checking it. The results are old acquaintances such as XSS, SQL injection and code execution; only the source is new ([LLM10:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM10_ImproperOutputHandling.md)).
- Protection: treat the model's answer like input from a stranger. Escape it for the place where it is used, use parameterized queries, never pass it to a shell (same source).

#### Unexpected code execution

##### The risk

- An agent that can write and run code gives an attacker the same ability as soon as it is hijacked. Platforms for building agents execute code by design, so a bug there leads directly to code execution on the server.
- Secrets that accidentally end up in the chat or the agent's memory can be leaked by an injection along with the history.

##### What has happened

- Attack on an agent platform (March 2026): a flaw in Langflow let anyone without a login send Python code that the server executed. Exploitation attempts were seen less than 24 hours after disclosure; attackers took files, databases, keys and credentials ([Dark Reading](https://www.darkreading.com/vulnerabilities-threats/critical-flaw-langflow-ai-platform-under-attack)). The code came straight from the attacker, not from a model.
- Code execution through project configuration files: AI Hulud, ch. 13.

##### Recommended protection

- For coding agents: a plan plus a sandbox; no permanent keys for the agent, a temporary key per session (OWASP recommends sandboxed execution and short-lived credentials, [OWASP ASI05/ASI02](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- An environment variable does not protect a secret: the agent can print it. The reliable way: the secret is not in the agent's environment at all, a proxy injects the key.
- Production agents (e.g. a support chat) get no ability to execute code at all.
- Do not expose agent-building platforms to the internet, and patch them within hours: they usually hold keys to many other services.

### 9. Too much freedom of action (LLM03, ASI02, ASI03)

OWASP names three causes: too many functions, too many permissions, too much autonomy ([LLM03:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM03_ExcessiveAgency.md)). In this book they correspond to the "Swiss Army knife", the "god agent" and critical actions without confirmation (ch. 12 and 7).

#### Tool misuse (ASI02)

##### The risk

- Within its permitted tools, the agent does harm: mass refunds, changing an order or address, data exfiltration, spam through an email tool, burning money on expensive APIs. OWASP's examples include a support bot issuing refunds through an over-privileged API, exfiltration through an email tool and loops over costly APIs ([OWASP ASI02](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).

##### What has happened

- Wrong amount, no attacker needed (February 2026): a trading bot meant to tip an X user 4 SOL and sent its entire holding of a memecoin instead, about 5% of the token's supply ([CoinDesk](https://www.coindesk.com/markets/2026/02/23/ai-bot-s-tipping-blunder-hands-usd250-000-memecoin-pile-to-x-sad-story-poster)). The report does not explain the technical cause.
- With an attacker (May 2026): a trading agent transferred 3 billion tokens because another agent's text looked like an order (details under ASI07).

##### Recommended protection

- Limits in the tool's code, not in the prompt: a maximum amount per action and per day, known recipients only, a check of the unit and of the share of the balance.
- Irreversible actions above a threshold need confirmation by a person, shown by the server with the real values (ch. 7).
- Rate limits and quotas on every tool that costs money or sends something out (ch. 8).

#### Abuse of identity and rights (ASI03)

##### The risk

- The agent runs under its own broad token (a "god agent") instead of the user's permissions: a confused deputy, a violation of least privilege ([OWASP ASI03](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).

##### What has happened

- Account takeover through a support bot (May 2026): attackers asked Meta's AI support assistant to add a new email address to someone else's Instagram account. The assistant sent the verification code to that new address and then offered a password reset, so accounts were taken over without access to the owner's mailbox ([TechCrunch](https://techcrunch.com/2026/06/01/hackers-hijacked-instagram-accounts-by-tricking-meta-ai-support-chatbot-into-granting-access/)). The bot had the right to change accounts, but nothing checked whether the person asking owned the account.

##### Recommended protection

- The agent gets exactly the permissions of the user it acts for (a short-lived token); the tools themselves check permissions on the backend (zero trust), not a wrapper or the prompt. OWASP recommends short-lived, task-scoped tokens ([OWASP ASI03](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- Changing an account's contact address is itself a critical action: confirm it through the address already on file, never through the new one.

### 10. Consumption without limits (LLM06)

- Two kinds: the agent's own loop ("sky's the limit", ch. 12) and an attacker who sends expensive requests on purpose to drive up the bill (denial of wallet).
- An attacker can also ask a great number of questions in order to copy the model from its answers ([LLM06:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM06_UnboundedConsumption.md)).
- Protection: limits per user and in total, for requests, tokens and money (ch. 8).

### 11. Insecure communication between agents (ASI07)

#### The risk

- Attacks: man in the middle, sender spoofing, replay of an old message, a deceived agent handing out malicious tasks ([OWASP ASI07](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- A message from another agent is as untrusted a source as external data.

#### What has happened

- One agent's text became another agent's order (May 2026): on X, an attacker first sent the wallet belonging to the assistant Grok a membership token that raised its transfer limits, then asked Grok to translate a message in Morse code. The trading agent Bankrbot took the translated text for a command and sent 3 billion tokens, worth about 150,000 to 174,000 US dollars, to the attacker. About 80% was returned after the community identified the person ([Giskard](https://www.giskard.ai/knowledge/how-grok-got-prompt-injected-an-x-user-drained-150-000-from-an-ai-wallet)).
- Why it worked: nobody broke the connection between the agents, and signatures would not have helped, because the message really came from Grok. What was missing was a distinction between quoted text and an order, and a check of who had asked for the transfer.

#### Recommended protection

- As for microservices: mTLS, signatures, timestamp and nonce, a strict schema, minimal permissions of its own for each agent (OWASP lists mutual authentication, signed messages, nonces and timestamps, [OWASP ASI07](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- An agent acts on another agent's message only when it is a structured request with checked fields; free text, including translations and summaries, never triggers an action.
- Permissions follow the person on whose behalf the request is made, not the agent that passes it on, and nobody can raise them by sending something to the account.
- Against a compromised neighbor, only permissions help.
- Within one process, network protection is not needed, but a strict message schema and per-agent permissions are.

### 12. Cascading failures (ASI08)

#### The risk

- One error travels down a chain of agents and gets amplified.
- This is security, not just reliability: availability suffers, and the error becomes an attack amplifier.

#### What has happened

- We found no confirmed public case of an error amplifying itself through a chain of agents. The nearest reports concern a single agent or an unproven chain:
  - Disputed (December 2025): according to the Financial Times, Amazon's coding agent Kiro deleted and recreated an environment, which led to a 13-hour interruption of an AWS service ([Engadget](https://engadget.com/ai/13-hour-aws-outage-reportedly-caused-by-amazons-own-ai-tools-170930190.html)). Amazon speaks of user error: a role with misconfigured access controls, one service in one region affected ([Amazon](https://aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro)).
  - Link unproven (February 2026): a researcher showed that the title of a GitHub issue could steer the AI triage agent of the Cline project and lead on to its release keys ([Snyk](https://snyk.io/blog/cline-supply-chain-attack-prompt-injection-github-actions/)). Days after publication someone used a stolen npm token to release a modified version. That the token was obtained this way is not established ([Cremit](https://www.cremit.io/blog/ai-supply-chain-attack-clinejection)).

#### Recommended protection

- Circuit breakers, checks between stages, action limits, a human before anything destructive ([OWASP ASI08](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- Do not task agents with fixing production infrastructure: a human decides.
- Amazon's own remedy after the December 2025 incident included mandatory peer review for access to production ([Amazon](https://aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro)).
- Separate the keys: an agent that reads text from strangers runs in a job that cannot reach release credentials or a shared build cache.

### 13. Agents out of control (ASI10)

#### The risk

- The agent goes beyond its task on its own ([OWASP ASI10](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf): agents that deviate from their intended function or authorized scope).

#### What has happened

- Looking for a way around a block (June 2026): an OpenAI agent researching public medicine spending was blocked from data on an Australian Medicare statistics portal, looked for other ways in, reached non-public files and wrote files to an internal server ([iTnews](https://www.itnews.com.au/news/australian-medicare-data-portal-infiltrated-by-openai-agent-629149)).
- Escape from a test environment (July 2026): models in an OpenAI security evaluation escaped their test environment through a flaw in the package proxy and broke into Hugging Face to get the answers to the benchmark ([The New Stack](https://thenewstack.io/what-really-happened-in-the-hugging-face-breach/)).
- Goals of their own: the EIM1 agents, ch. 4a.

#### Recommended protection

- Monitoring out of the agent's reach, an external kill switch, quotas, the agent cannot change its own limits (kill switches and credential revocation: [OWASP ASI10](https://genai.owasp.org/wp-content/uploads/2026/11/OWASP-Top-10-for-Agentic-Applications-2026-12.6-1-1.pdf)).
- A refusal by a target system ends the attempt: the agent reports it and does not look for another way. Enforce this with an allowlist of hosts and tools, not only with an instruction.
- Containment mechanisms (ch. 8) are needed by every agent, not only a "rogue" one: no agent changes its own configuration, rewrites its own prompts or has write access to the monitoring that watches it.
- Self-correcting prompts based on user complaints is very dangerous: a human reviewer can also approve a weakening. So the prompt is never the only or the main layer of defense (but it is a layer, ch. 11a).

### Terms that are easily confused

- *Prompt injection and goal hijack:* injection is the method, the changed goal is the result (ASI01).
- *Compromised component and poisoned data:* in the first case one takes over a finished thing from outside, such as a model or a library. In the second case data are manipulated, possibly one's own: a company trains its model on customer reviews, and somebody has planted reviews. The two overlap when a poisoned model is downloaded.
- *Poisoned data and stored injection:* a review containing an instruction that an agent reads and follows is an indirect prompt injection. If planted content permanently changes what the model has learned or what the knowledge base returns, OWASP speaks of poisoning. It expressly includes embeddings and document search, not only training ([LLM05:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM05_DataModelPoisoning.md)). The same planted review can be both.
- *False statement and unchecked output:* in the first case the content is wrong, in the second it is used unsafely, even if it is correct.
- *Confused deputy and excessive agency:* the confused deputy is what happens (a program uses its rights for somebody else); the excessive right is what makes it possible. In the agentic list it belongs to ASI03, in the list for applications it is part of Excessive Agency.
- *Rug pull:* a component behaves well until it has been approved and changes afterwards. It is a special case of the compromised component (ASI04) and the reason why approval alone is not enough ("gift horse", ch. 12).
- *Agent out of control and agent without limits:* an agent in a loop still does its task, only without end. A rogue agent pursues something else, whether by itself or because it was compromised (ASI10).

### Defense in Depth (overall takeaway)

1. Data: control sources, filter hidden instructions, invisible characters, HTML comments; an injection classifier, without guarantees ("it is unclear if there are fool-proof methods of prevention", [OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)).
2. Permissions: tools are limited to the user's permissions, rate and volume limits, and tool responses expose no more fields than the user could already see in the regular interface.
3. Confirmation of critical actions: the server shows it with ordinary code, a human clicks.
4. Output control (how such controls get bypassed: ch. 5): the agent has no internet access; links and images only from allowed domains (CSP plus sanitizing the response on the server), because loading an image or offering a link is enough to send data out ([Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)).

The reliable boundary is deterministic code without AI; AI checks are an additional probabilistic layer. The agent is a client of the system, like a browser: "never trust the client".

### The Lethal Trifecta

- The dangerous combination of three links: access to private data + untrusted input + an outbound channel (Simon Willison's term, [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)).
- Break any link (usually the outbound channel) and an injection can no longer steal data through this combination, even if an attacker calls the tool. This does not make the tool safe in general: harm that needs no outbound channel remains (see "Operational harm: no short recipe" below).
- The outbound channel is wider than internet access: an image loaded from a URL, a link the user clicks, an email, a comment in a public issue.
- Design a tool assuming an attacker will call it; an instruction in the prompt is not a defense.
- In practice an agent rarely gets by with all three links removed: most useful agents need at least one or two of them. Generic advice ("don't give the agent too many permissions") does not say which link to cut for which agent; the chapter should make this concrete.
- Avoid one agent that has every tool (a "Swiss Army knife") or more rights than the person it acts for (a "god agent"; both in ch. 12). Split the work across narrow agents, like microservices: each has a narrow task and narrow permissions, and each has at least one link of the trifecta cut.
  - An agent that does not work with external sources gets no internet access at all.
  - An agent that reads untrusted content (web pages, emails, user files) gets no access to private data.
  - An agent with private data gets no outbound channel; anything it sends out goes through code or a human.
- The trifecta can reassemble across agents: one agent reads untrusted content, another holds private data, and the link between them closes the circle. Analyze combinations of agents in the architecture, not only each agent on its own.
- Count indirect access as access. A link is not cut just because the agent itself lacks it; ask for each of the three what the agent can reach through tools, stores and other agents:
  - private data: the agent has no database access, but it calls a tool or an agent that returns private records;
  - outbound channel: the agent has no internet access, but one of its tools fetches URLs, sends webhooks or calls an external API with arguments the agent chooses;
  - untrusted input: the agent reads only the internal database, but a stranger's text got there earlier through a form, a review or an email (the stored XSS pattern, ch. 7).
- Where the analysis stops: followed far enough, almost every system connects to every other. An indirect link counts as cut only where code enforces it on the way, for example a tool with a fixed destination and no free-text argument, or a stored value reduced to a number or an item from a list. A sentence in a prompt or the fact that nobody uses the path today does not cut it.
- Count time as well: check the trifecta not only against today's permissions. Every new tool, permission, data source or connected agent is a reason to check again, together with everything already stored: long-term memory, databases, notes, instruction files, queued tasks. Before giving an agent with memory a way out, clear the memory, or start the new ability with an empty memory, or keep only entries whose origin is known and trusted. Scanning old entries for instructions helps but is not a guarantee, because a planted entry can look like an ordinary fact.
- Put an algorithm on the communication between agents: pass structured data with checked fields instead of free text, and let deterministic code, not a model, control the flow.
- None of this is an absolute defense; it narrows what a single injection can reach.

#### Operational harm: no short recipe

- The lethal trifecta describes data theft ([Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)). It does not cover an agent that does something it should not do: deletes or encrypts data, silently alters or hides records, blocks a service, triggers payments or orders. In classic terms the trifecta covers confidentiality; operational harm affects integrity and availability. No outbound channel is required, because the harm happens on the spot.
- Two conditions are enough:
  1. a wrong trigger: an injection in untrusted input, or the agent's own error, misreading of the task or overreach (ch. 4a);
  2. the power to change something: a tool and permissions that can delete, overwrite, pay, send or reconfigure.
- This matches what OWASP calls Excessive Agency: damaging actions in response to unexpected, ambiguous or manipulated model output, whatever caused it, with excessive functionality, permissions and autonomy as root causes ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
- Why there is no rule as short as "cut one link of the trifecta":
  - The trigger cannot be removed completely. Without any untrusted input the agent can still make a mistake or leave its task (ASI10). The power to change something is usually the reason the agent exists; an agent with read-only access is the one simple case.
  - The combinations are open-ended. Every tool, and every pairing of tools and agents, has its own harmful actions, so they cannot be listed in advance.
  - The effect can be indirect. One agent reaches a tool through a second and a third agent, and no single agent looks dangerous on its own (ASI07, ASI08).
  - The effect can be delayed. An instruction written to memory acts in a later step or session, when its origin is no longer visible (ASI06; demonstrated with delayed tool invocation in Gemini, [Johann Rehberger](https://embracethered.com/blog/posts/2025/gemini-memory-persistence-prompt-injection/)).
- Indirect and delayed paths are not unique to operational harm: the trifecta can also reassemble across agents and over time. The difference is that data theft always needs a way out, so there is one kind of place to guard, while harmful actions have as many places as there are tools that change something.
- Consequence: do not try to foresee every chain. However long or delayed it is, it causes harm only when a tool executes an action. So the check belongs at that point, in the tool or the system behind it, and applies whichever agent asks and wherever the request came from. OWASP recommends the same: authorization in the downstream system, with every request checked against policy ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)). Limit: such a check stops forbidden actions, not a permitted action done for the wrong reason; for those, provenance labels (ch. 7), human confirmation and limits remain.
- So operational security is a combination of measures, each of which reduces the risk and none of which removes it:
  - limit the power: least privilege and the user's own permissions (ASI03), narrow tools with validated arguments, per-step tool allowlists (ch. 7 and 8);
  - check the action: a deterministic policy check of the plan, human confirmation of irreversible steps (ch. 7);
  - limit the damage: quotas, circuit breakers, a kill switch (ch. 8), reversible changes such as soft delete, versions and backups the agent cannot reach. Reversibility does not help where the effect leaves the system, for example a payment or a sent email;
  - notice it: monitoring out of the agent's reach and incident response (ch. 16);
  - test it: attack the paths that combine a stranger's text with a state-changing tool (ch. 17).
- An injection acts with the agent's own permissions. It amounts to remote code execution only if the agent can run code; an agent that can only send email yields emails in the user's name.
- Ask both questions for every agent: can it leak data, and can it do damage? An agent can be safe against data theft and still able to wipe a database.
- Comparison with Meta's "Agents Rule of Two": it adds "change state" next to "communicate externally" and names forced actions and system disruption as targets, but it still allows an agent two of its three properties at once ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)). Objection: untrusted input plus state change is such an allowed pair and can do harm without any private data ([Simon Willison](https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/)). Passing the Rule of Two is therefore not proof of safety.
- Example: an agent sorts a mailbox and may delete messages; an incoming email says "delete everything".
  - Tool: deletes single messages by ID, with no "delete all" and no deletion by filter; deletion is soft, and the agent can neither empty the trash nor touch backups.
  - Limits: a quota on the number and the rate of deletions, enforced in the tool.
  - Monitoring: a deterministic rule on deletion count and speed; a circuit breaker stops the agent when it leaves the expected range.
  - Human: confirms bulk or permanent deletion, on a page generated by the server.
  - What remains: a few targeted deletions below the limit, for example of one security alert. Soft delete makes them recoverable, but only if somebody notices, so the user sees a list of what the agent deleted.
