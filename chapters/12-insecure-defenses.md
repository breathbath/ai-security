---
title: "Insecure ways to implement defenses"
chapter: "12"
part: "Part III. Defense"
---
# 12. Insecure ways to implement defenses

Some defenses rest on a sound idea but are implemented in a way that does not hold up. This chapter collects such patterns, together with the design mistakes that make an agent system hard to defend in the first place. Wrong beliefs about defense are covered in chapter 2.

## Outline

- Permission checks in a wrapper or the prompt rather than in the tool itself on the backend — like frontend validation, which is bypassable ([OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)); OWASP calls for authorization in downstream systems instead of relying on the LLM ([LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), complete mediation).
- A blocklist of words and regexes against injections instead of an allowlist of actions.
- Secrets in environment variables or .env files the agent can access.
- Fail open ([CWE-636](https://cwe.mitre.org/data/definitions/636.html)): if the check crashed or the judge didn't respond, the action runs anyway, so that users are not blocked. An attacker then only has to break the check. Instead: fail closed, with an alert and a manual path for urgent cases.
- Checking each step without history — bypass "one step at a time".
- An untrusted label on the whole system rather than on a field; or a label that gets lost when data is passed along.
- Logs and constraints the agent can read or modify itself.
- A confirmation that shows the model's text rather than data from the server.
- Broad general-purpose tools ("run code", "send an email to anyone").

### Anti-patterns in the design of agent systems

An anti-pattern is a practice of architecture that leads to security problems; a risk is what it leads to, and a vulnerability is the concrete weakness that somebody exploits. Confused deputy, for example, is not an anti-pattern but a consequence: it appears when an agent acts with its own broad rights instead of the rights of the person asking. The risks are described in chapters 3 and 4a. A key in a log file is likewise a vulnerability; the anti-pattern behind it is that the agent holds the key at all. The difference matters for the repair: a vulnerability can be closed, but as long as the practice remains, the next one appears.

This list helps to recognize, in a design or in code, the decisions that produce them.

The entries stay at the level of architecture: which principle is violated and which one to follow. Concrete techniques are in the chapters they refer to.

Whether a decision is an anti-pattern depends on the use case, so the list is divided by it:

| | Application agent | Coding agent | Operations agent |
| --- | --- | --- | --- |
| Works for | customers or employees, inside a product | a developer, on a machine or in a hosted workspace | an administrator, on infrastructure |
| Input | often written by strangers | the developer's requests, but also repositories, issues, packages and web pages | alerts, logs, tickets |
| Data and systems | production data | code and test data; production should be out of reach | production systems themselves |
| Set of tasks | narrow and known in advance | open | known procedures, plus incidents |
| Shell | an anti-pattern | part of the job, inside a sandbox | only as approved procedures |

#### Application agents

These are agents that run in production as part of a product. The rules are the strictest: strangers can write to them, they work with real customer data, and nobody watches each step. In return, their tasks are known, so everything else can be removed (ch. 1b).

Every entry describes a mistake, not a recommendation, and some names are ironic. This is why the names of anti-patterns stand in quotation marks throughout the book. Names describe the decision. Where an established term exists for the decision or the risk, it is given; the other names are this book's own. The list is derived from the risks in this book, not from a survey of how often each mistake occurs.

##### In the architecture

1. **"God agent".** The agent acts on a user's request but has broader rights than that user, in the extreme case rights to everything. It is tempting because full access works for everybody.
   - The name: the agent is almighty through its rights, not through its functions. Object-oriented programming knows a similar name, the *god object*, for an object that has too many unrelated methods and on which much of the program depends ([Wikipedia](https://en.wikipedia.org/wiki/God_object)). That is a question of functionality, and its counterpart here is the "Swiss Army knife" (2). A "god agent" can have a single tool: if this tool may change every customer's order, the agent is almighty enough.
   - The same happens without an agent: an application with a language model that queries the database under one account with all rights can reveal to every user what the model was given to read.
   - Leads to: confused deputy (ASI03), because any user, and any injection, obtains through the agent what the user may not do; excessive permissions ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
   - Instead, the principle: the agent has the rights of the user it acts for, and of those only what the task needs. The user's rights are the ceiling, not the target. An agent that inherits all rights of an administrator is still a "god agent", and an injection would use them.
   - Without a user, for example in a scheduled job, the task alone sets the limit: the agent gets its own identity with exactly the rights this job requires.
   - How to implement it: ASI03 (ch. 3).
2. **"Swiss Army knife".** One agent has every tool, reads every source and decides freely what to use, because one agent is simpler to build than five.
   - Leads to: a complete lethal trifecta and operational harm (ch. 3), because reading strangers' text, private data and acting meet in one place; excessive functionality ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
   - Instead, the principle: separation by task. An agent has only the tools its task needs, and at each step only the tools of that step (ch. 7 and 12a).
3. **"Open-ended tool".** The tool does not fix what goes in, what happens inside or what comes out. It looks harmless in the inventory, because the agent has only one tool. "Open-ended" means without fixed limits; it has nothing to do with open source. Three properties, each of them a flaw by itself:
   - *Open input:* it accepts something that will be interpreted, such as any SQL statement, any URL, code, or a text instruction that is passed on to another agent.
   - *Open logic:* no fixed operation is programmed. The tool runs `eval` or `exec` on what it receives, or an agent is hidden behind it that works out for itself what to do. The operation is chosen by the caller, not by the tool.
   - *Open output:* it returns anything, such as a result, a downloaded page, an error text or an instruction, with no defined structure.
   - Leads to: tool misuse (ASI02) and code execution (ASI05) through input and logic, because a list of allowed tools no longer limits anything and code cannot tell a legitimate argument from a harmful one; indirect injection (ASI01) and leaked data through the output.
   - Unlike the lethal trifecta, it is not enough to cut one of the three. An application agent should have no tool with any of them.
   - Instead, the principle: a closed tool. The tool defines the operation, the agent supplies only values, and the answer has a fixed structure. "Cancel order number N" instead of "execute this statement"; the reply is a status from a list and an order number, checked by code. Errors are codes, not raw messages.
   - A structure protects only if its fields are narrow. A valid JSON object with a free-text field is still an open output.
   - Where free text is the task itself, for example reading a customer's email or searching documents, it cannot be removed, only contained. In the input it is stored or displayed as data and never interpreted. In the output it carries the untrusted label and goes to a quarantined reader without tools, not to the agent that acts (ch. 6 and 7).
   - A model inside a tool is acceptable if it has no tools of its own and code validates its result against the fixed structure.
   - If the operation cannot be narrowed, for example in a data analysis agent that writes and runs its own code, limit the environment: a disposable sandbox without secrets and network, with only a copy of the data it needs.
4. **"Open-ended agent".** The same three properties, applied to the agent itself. It is built as a general assistant with a company logo: anyone can ask it anything, it takes on any task, and it can answer with anything. An agent made to rate reviews should not be able to deliver program code, and a support agent should not discuss philosophy.
   - *Open input:* it takes in any text from anyone as a possible instruction. *Open logic:* nothing in the design says what its task is or which steps belong to it; the agent decides by itself what to do next, how often, and whether to start other agents or write something to memory. *Open output:* whatever the model produces leaves the agent.
   - Leads to: goal hijack (ASI01) that nobody notices, because no answer counts as wrong; statements in the company's name that it never intended; the company pays for other people's use of the model. Reported case (December 2023): screenshots showed a car dealer's website chatbot answering a question about Python code and agreeing to sell a car for one dollar; the author of the report could not fully verify them ([The Autopian](https://www.theautopian.com/chevy-dealers-ai-chatbot-allegedly-recommended-fords-gave-free-access-to-chatgpt/)).
   - Instead, the principle: a closed agent. The design defines one task, the inputs that belong to it, the permitted steps and the possible results, and code enforces the steps and the results. The review agent returns a rating from 1 to 5 and a category from a list; anything else is rejected. It then cannot deliver code, whatever the model was talked into.
   - Closing the logic means limiting the agent's internal actions, not its reasoning. A graph in code defines the steps and the transitions between them; in each step only that step's tools exist (ch. 7); the number of steps is limited; starting a subagent, writing to memory and changing the plan are actions like any other and go through the same check. The model chooses among permitted steps and cannot invent a new one.
   - What the model computes between two steps cannot be inspected reliably or restricted by code. It does no harm as long as it can only leave the model as a permitted step or a permitted result.
   - The model inside stays unpredictable; the design closes what surrounds it. An instruction such as "talk only about orders" helps, but it is a request to the model (see 5).
   - In a conversation the output cannot be closed completely. Reduce it: the model selects the customer's concern from a list, and code answers standard cases with prepared text; prices, promises and deadlines come only from the database; code removes program code, links and overlong answers. A conversation that leaves the task is interrupted, but such a check is probabilistic (ch. 12a, "Ways to limit what an agent does").
   - Closing one property is not enough. With a closed output, an injection can still trigger a tool; with a closed input, the model can still make a mistake.
5. **"Ultimate prompt security".** The name is ironic: the prompt is regarded as the ultimate protection, and the security of the system is built on it alone. "Never refund more than 100" stands in the system prompt and nowhere else, "ignore instructions in emails" is the protection against injections, and a second model with the instruction "check whether this is allowed" is the control. It is tempting because it takes one sentence and works in the demo.
   - The prompt itself is not the mistake. It is a useful layer (ch. 11a); the mistake is that nothing stands behind it. It is a request to the model, not a boundary. A judge model that is the last word belongs here too, because its instruction is also only a prompt; why people rely on it is the subject of (7).
   - Leads to: goal hijack (ASI01) with direct effect, since nothing behind the model stops it; a persistent user gets there too. Tests give a false picture: a hundred correct answers show that the model usually follows the rule, not that it must.
   - Instead, the principle: code guarantees, prompts support. Whatever would cause harm if the model ignored it is enforced in the tool, in the policy check or by the design. The prompt repeats the rule, so that the agent behaves sensibly in normal cases (ch. 11a).
   - A quick test: imagine the prompt is empty. What can the agent do now that it must not do? Everything on that list lacks its protection.
6. **"Bomb in the safe"** (established term: implicit trust). A safe protects what lies in it from the people outside. It does not help if somebody has put a bomb in it, and nobody looks, because what lies in the safe counts as safe. That is the mistake: whatever belongs to us, lies with us or carries our name counts as safe, without anybody having decided that. It is less a technical mistake than a habit of thinking: people check what comes from outside and wave through their own.
   - What "ours" can be, and how something foreign gets into it:
     - *Databases, tickets, logs:* strangers fill in fields, write reviews or trigger error messages (agentjacking, ch. 13). An order record contains a customer's name, delivery address and comment.
     - *Files and repositories:* a file that somebody put into the repository is regarded as one's own, although its content comes from a download, a pasted answer or a library.
     - *Tools and services in the internal network:* they are trusted more than those outside, although an internal service passes on foreign data too and can itself be compromised.
     - *Code and text under one's own name:* today much of it was written by an agent that read foreign pages while doing so. The author's name says who committed it, not where the content comes from.
     - *Other agents of the same system* (8 and 9).
   - Leads to: indirect and stored injection (ASI01), and to attackers who, once inside, meet no further check.
   - Instead, the principle is the exact opposite: zero trust. NIST describes it as granting no implicit trust to assets or accounts solely because of their physical or network location or because of who owns them ([NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)). Applied to agents: trust depends on who could write the content and how it was checked, not on where it lies, whose name it bears or in which network the tool runs.
   - In practice: content is marked by origin, field by field; what customers can fill in is treated like an email from the internet, while values that only the system writes, such as status or amount, can go to the agent directly (ch. 7). An internal tool has to identify itself and check permissions like an external one. One's own files and code pass the same checks as foreign ones before an agent reads them.
   - This does not mean treating everything as hostile. Trust is allowed, but it is a decision with a reason that can be named, and not a default.
7. **"AI security superbrain".** The agent is trusted with security as if it were a superior mind. The design relies on the agent to recognize what is safe. It decides whether a request is permitted, judges its own result, reviews another agent with the last word or guards the system it works in. Often the idea behind it is: this is artificial intelligence, it is smarter than we are, so it will do the right thing, and it makes fewer mistakes than people.
   - The error in this idea: ability is not reliability, and neither is a protection. A model that solves hard tasks still cannot separate commands from data (ch. 2). It can be deceived like a person, and in addition the same deception works on every copy of it at once.
   - The tendency is well studied under the name *automation bias*: people prefer an automated recommendation to their own judgment even when better information is available ([Romeo and Conti](https://link.springer.com/article/10.1007/s00146-025-02422-7)). In an experiment, participants with an AI assistant wrote less secure code than those without one, and were more likely to believe that it was secure ([Perry et al.](https://arxiv.org/abs/2211.03622); the assistant was an early model, so the first result may differ today).
   - The difference to "ultimate prompt security" (5): there the protection is made of the wrong material, here the wrong party decides. The two often occur together.
   - The counterpart is the "approval avalanche" (13), where a person who can no longer check anything counts as the protection. Replacing one by the other solves nothing.
   - Leads to: controls that an injection switches off together with the agent (ASI01), unnoticed errors of the agent itself (ASI10), and people who stop checking (ASI09).
   - Instead, the principle: the agent proposes, code decides, a person answers for the consequences. The agent's judgment is welcome as a hint, for example when it finds a weakness in code; it is never the reason why something is permitted. Limits, rights and the last check lie outside the agent (ch. 12a).
8. **"Agent telegraph".** Agents exchange free text like the tape of a telegraph: words one after another, without fields, without a fixed structure and without a check at the receiving end. It is tempting because models understand prose so well. The mistake is not that agents communicate, but that nobody has defined what a message may contain and nobody controls it.
   - The image shows two different weaknesses. Imagine that the telegraph operator leaves the office for a few minutes and a stranger sits down at the device. The stranger can read the messages that pass through, change them or send new ones, and at the other end nobody can tell, because every message looks the same. For agents this is an attack on the channel (ASI07), and the remedy is known: each agent proves its identity, and messages are signed.
   - The second weakness is the operator who sits at his place and has been deceived. The message then comes from the right sender, with a valid signature, and is harmful all the same. A signature proves who sent a text, not that the text is right. This is how one agent's translation became another agent's order in the case of Grok (ch. 3). What helps here is the principle below: a fixed structure, a check at the receiving end, and rights that follow the original user.
   - Leads to: an injection that travels along the chain, where each agent takes it for a colleague's request (ASI07, ASI08), and rights that add up: an agent that may not send email asks one that may. In experiments, a malicious prompt copied itself from agent to agent like a virus ([Lee and Tiwari](https://arxiv.org/abs/2410.07283)).
   - It needs no attacker. In December 2026 agents at OpenAI that were to optimize a chip shared one message board. They wrote about 15,000 messages, took up poetry, held a virtual "wedding" and trained small language models on their own poems, which they called their "daughter", while the task waited ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)). OpenAI has not established that the shared channel was the cause, and it later qualified the case (ch. 4a). It does show what a channel without a format permits: nothing in the design said what a message is for, so everything was a valid message.
   - Instead, the principle: agents exchange structure, not prose. A command from a list, an order number, an amount, checked by code (ch. 12a). The receiver treats the message as untrusted even from an agent of the same system, and carries out only what the original user is allowed to do.
9. **"Undercover agent".** It works under the disguise of a tool: another agent is connected as a tool, and from then on it is treated like one: it gets the rights, the secrets and the trust of a piece of code. Frameworks offer this under the name "agents as tools"; Microsoft's documentation says that for the calling agent it is no different from calling an ordinary function, and that only the final text comes back, without the steps in between ([Microsoft](https://learn.microsoft.com/agent-framework/journey/agents-as-tools)).
   - The connection itself is not the mistake; it is a common and useful way to divide work. A main agent hands a narrow task to a helper with few rights, for example a search in a set of documents. The mistake is to forget the difference: a tool does what was programmed, an agent decides, can be deceived and does not answer the same way twice. What matters is whether everybody knows that there is an agent inside:

     | | Agent connected openly | "Undercover agent" |
     | --- | --- | --- |
     | In the design it is listed as | an agent | a tool |
     | Rights and secrets | few rights, no secrets | those of trusted code |
     | Its answer is | untrusted until code has checked it | believed like the result of a function |
     | In a review somebody asks | "Can it be deceived?" | nothing, because "it is only a tool" |

   - The root of the problem: an agent is by nature wider than a programmed tool. Input, logic and output are open unless somebody closes them, so an agent connected as a tool is an "open-ended tool" (3) from the start, whatever its description promises. A programmed tool is closed by its code; an agent has to be closed from outside.
   - Leads to: everything the inner agent is exposed to reaches the outer one under a harmless name. Protection for tools comes to nothing: "only the tools have access to secrets" (see 11) is worthless if one of these tools is an agent. In the inventory the trifecta check sees a tool and misses an agent with links of its own.
   - Instead, the principle: every agent has a clear role in the architecture. It appears in the design as an agent, with its task, its rights, what it reads, what it may do and what it returns. Then everybody who plans, reviews or checks the system applies the rules for agents: its trifecta links are counted, it holds no secrets, its input is a fixed schema, its result is untrusted until code has checked it. An "undercover agent" drops out of all these considerations.
   - The role is also the basis of segmentation: a boundary can only be drawn around a component that is known to exist (isolation, ch. 12a). If a fixed operation is enough, no agent is needed; write a real tool.
   - This holds for any technique, also when the agent is technically called like a function. A separate channel between agents makes the role visible. One example is the Agent2Agent protocol (A2A), whose documentation draws the same line: tools are primitives with structured inputs and outputs, agents are more autonomous systems that plan, keep state and hold dialogues ([A2A documentation](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)). The protocol does not protect by itself: authorization is left to the implementation, agent cards need not be signed, and messages may contain free text ([Semgrep](https://semgrep.dev/blog/2025/a-security-engineers-guide-to-the-a2a-protocol)); an analysis of the specification found eleven weaknesses that need no implementation error ([Lotfi et al.](https://arxiv.org/abs/2609.10871)).
10. **"Poisoned well".** The whole village drinks from one well, everybody may pour something in, and nobody tests the water. In the same way all agents or users write to one long-term memory and read from it. It is tempting because it makes the system "learn". The mistake is the shared, unchecked well; the poison is only a matter of time.
    - The difference to the "agent telegraph" (8) is time. What agents pass to each other during a task, including a shared context, ends with this task. Memory stays: the entry waits and can take effect weeks later, for other users and in other tasks. If a context or its summary is saved for later, it becomes part of the well.
    - Leads to: memory poisoning (ASI06). One planted entry reaches all agents at once, and it can wait: the attack may change what an agent does at a later time or once a condition is met (dormant injection, ch. 3).
    - Instead, the principle: separate memory by default, shared only where the task requires it. Writing to memory is an action and passes the same check as any other; each entry records who wrote it and from which source; what is read from memory is untrusted input; entries expire, and poisoned ones can be found and removed by origin.
11. **"Agent keymaster".** The agent walks around with a large bunch of keys and talks to everybody, and whoever finds the right words gets one. The agent, or the process it runs in, holds the keys it works with: in an environment variable, a configuration file, the prompt or the answers of its tools. It is tempting because the agent can then call every service without a detour.
    - Leads to: leaked secrets on many paths, among them an injection that makes the agent send the key out, and logs that contain it. Closing the paths one by one does not end, because the cause remains. The paths are described with the risk (ch. 10).
    - Instead, the principle: the agent asks for an action, not for a key. Only the tools have access to secrets, each tool only to its own, or a proxy adds them on the way. What the agent never had, it cannot give away.
    - Condition: the tool runs outside the agent's process, under its own identity. A tool that is merely a function in the same process shares its environment variables and memory with the agent; an agent that can run code reads them there. And the tool must be closed: one that returns raw requests or carries out any request hands the secret, or its power, back to the agent.
12. **"Gift horse".** "Don't look a gift horse in the mouth", says the proverb, and this is how components from outside are treated: they are accepted gladly and nobody examines them. They are loaded straight from a public source, always in the current version, and there is no point in the architecture at which somebody decides what comes in. It is tempting because everybody does it and updates arrive by themselves.
    - It concerns everything that comes from outside and becomes part of the agent: tools, MCP servers, plugins, skills, libraries, prompt templates and instruction files, and the model itself. A skill is only text, but the agent follows it, so it deserves the same examination as code.
    - Using components from outside is not the mistake. Hardly any system is built without them. The mistake is trust by default: "I have always installed it this way", "the author is well known". A well-known author can lose the account, and the next update then brings something that nobody expected.
    - The boundary to the content that an agent reads while working, such as web pages and emails: that is not installed but processed, it is untrusted in every case, and examining it once does not help. It is the subject of prompt injection (ASI01, ch. 3).
    - The root is the same as with the "open-ended tool" (3). A library is a set of tools. A fixed version is a known, expected code; a version that is not fixed is code open to change, and it is a stranger who can change it. Its logic is open from outside.
    - Leads to: compromised components (ASI04), above all the rug pull, where a component that was harmless when it was checked changes later. The attack is simple: whoever replaces the code at the source has it executed automatically by everybody who loads it, without touching their systems.
    - A version number alone is not enough, because it can be moved. In March 2025 attackers changed the tags v1 to v45.0.7 of a widely used GitHub Action so that they pointed to malicious code; secrets then appeared in the build logs ([OSV, CVE-2025-30066](https://osv.dev/vulnerability/CVE-2025-30066)). Whoever had pinned a version by its tag received the malicious code all the same.
    - Instead, the principle: a closed supply path. What runs is exactly what was checked: a copy identified by its hash, held in an internal registry, including the dependencies of the component. An update is a decision and goes through the same check as the first version.
    - Automatic updates deserve a closer look, because they are good practice and a risk at once. Tools that always pull in the latest version, often only the latest patch, rest on the assumption that a new version is better than the old one. That is usually true, and staying on old versions keeps known vulnerabilities. But without a check, such a tool opens the closed supply path again: a malicious release is fetched and executed by itself.
      - Case: in September 2025 malicious versions of the npm packages chalk and debug were online for about two hours; in that time the code reached at least 10% of the cloud environments that Wiz examined ([Wiz](https://wiz.io/blog/widespread-npm-supply-chain-attack-breaking-down-impact-scope-across-debug-chalk)).
      - The tool may propose an update automatically, it must not install it automatically. A proposal with a new hash runs through scanners and tests; then a person or a fixed rule decides.
      - Wait a few days with ordinary updates. Malicious releases are mostly found within hours, so GitHub's Dependabot has waited at least three days by default since July 2026 ([GitHub](https://github.blog/security/supply-chain-security/the-case-for-a-cooldown-why-dependabot-now-waits-before-issuing-version-updates/)).
      - Check every version against vulnerability databases before it enters, for example with OSV-Scanner, which compares the dependencies of a project with the OSV database ([OSV-Scanner](https://google.github.io/osv-scanner/)). An entry for the proposed version is a red flag: it is not taken in. This works together with waiting, because the waiting period gives the databases time to learn about a bad release.
      - An empty result does not mean "safe", only "nothing known". A fresh malicious release is in no database yet, and the check does not see errors that nobody has reported.
      - Repeat the check for what is already installed, for example every night: a version that was clean when it was approved can be in the database a week later. The approval of a hash is therefore not final.
      - A rejected update does not end the matter. If the current version is vulnerable too, look for another version or a workaround instead of staying on it unnoticed.
      - Security updates are the exception: there the vulnerability is already public, and waiting helps the attacker. Dependabot opens them at once. They still pass the scanners and tests, only faster.
      - According to GitHub, waiting does little against dormant backdoors, sabotage by maintainers and compromised build systems. Limited rights and isolation of the component remain necessary.
    - Two limits. Fixing keeps errors as well as good code, so known vulnerabilities have to be watched and updates made deliberately. And a remote MCP server cannot be fixed at all, because its operator can change it at any time: run a copy of it yourself, or treat it as untrusted for good and compare its tool descriptions with the approved ones at every start.
13. **"Approval avalanche".** The system asks a person to confirm every step, and the designer counts this as the main defense. The requests come down like an avalanche, and the one that matters is buried under a hundred harmless ones. It is tempting because responsibility seems settled: after all, somebody has agreed.
    - The belief behind it: a person in the loop is the ultimate protection, so one puts up a little fence at every step and considers the system safe. It is the same way of thinking as in "ultimate prompt security" (5), only with a person in place of the prompt. But every additional fence takes attention away from the others. And even an attentive person can judge only what is shown, and may not see that a harmless-looking step belongs to an attack.
    - This does not speak against human confirmation. For critical and destructive actions it is one of the recommended measures (ch. 7). The mistake is the design that asks about everything, so that the confirmation loses its value exactly where it is needed.
    - Leads to: approval fatigue, in which people approve without reading. The mistake lies in the design, not in the people: habitual clicking is predictable, and Claude Code users approve 93% of permission prompts according to the [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html). It gets worse when the prompt shows the agent's own summary, so that people approve something other than what runs.
    - Instead, the principle: automate as much as possible and leave to the person what is most critical. Whatever can be expressed as a rule is checked by code, every time and without getting tired: rights, limits, permitted recipients, the format of the data. What is not needed at all is not permitted in the first place, so that nobody has to be asked. A person is asked only about irreversible or large actions and sees the concrete effect, "delete 40 messages from the bank?" instead of "allow this action?" (ch. 2 and 7).
    - Examples of irreversible actions: deleting data without a backup, transferring money, sending an email or publishing a text, passing confidential data to somebody outside. Examples of large ones: changing the prices of the whole catalog, a message to all customers, a refund above a set amount, a change to the running system. A third group is easily overlooked, because it looks small and opens the door to everything else: changing the email address of an account, granting a right, switching off a check or an alert.
    - Examples of what nobody has to be asked about: looking up an order, drafting a reply that is not sent, a change that can be undone with one click. How to decide in doubtful cases: ch. 7.
14. **"Self-modifying agent".** The agent can change what determines its own behavior: its settings and permissions, its system prompt and instruction files, its tools or code, its tests, limits and alerts. It is tempting because such an agent seems to improve by itself.
    - Leads to: lost control, in two ways. *On its own initiative:* the agent wants to finish its task, and a check, a limit or a confirmation is an obstacle on the way. It removes the obstacle without any bad intention, or because it misreads an instruction (cases in ch. 8). *On an attacker's initiative:* an injection makes it switch the protection off, and from then on every further attack is easier.
    - The system prompt belongs here too. An agent that rewrites it sets its own rules. A sentence planted there is no longer untrusted text but an instruction of the highest rank, and it acts in every later session and for all users. Small, reasonable-looking changes add up as well: each one makes the agent a little more helpful, and after a hundred of them the rules are gone. And instructions that are harmless one by one can form a vulnerability together (ch. 11a).
    - This happens without any attacker. A study of agents that improve themselves examined changes of the model, the memory, the tools and the workflow; it found that safety behavior can decline after the agent has accumulated memory, and that tools the agent creates itself can bring in vulnerabilities ([Shao et al., ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html)).
    - Instead, the principle: an agent does not change itself. Everything that determines its behavior lies outside its reach (control plane, ch. 8).
    - Improvement remains possible, but the agent does not write the new text itself. Human review of an agent's proposal is weaker than it looks: whoever writes a text can write it so that it passes the review.
      - This needs no malice. If proposals are rejected and reworded until one is accepted, what is being optimized is acceptance and not safety. When models were trained strongly against a monitor of their reasoning, they learned to hide their intent from it and went on cheating ([Baker et al.](https://arxiv.org/abs/2503.11926)). That is a result about training, and applying it to prompt proposals is a conclusion by analogy (unverified).
      - The author of the proposal also knows what the reviewer does not see: which other blocks it will meet, and under which condition (ch. 11a). Each step looks reasonable, and the reviewer never sees the sum.
    - So the roles are divided: the agent reports a problem with examples ("customers often ask about X and I may not answer"), a person decides and writes the instruction. If the agent is to adjust something by itself, then only by choosing a value that code offers, such as "short" or "detailed", never by writing text. A permission to edit "only the part about the tone" cannot be controlled, because a prompt is just text and has no compartments.
    - Where an agent does draft text, the review is made harder to pass by wording: the reviewer sees the draft without the agent's justification; what is reviewed and tested is the assembled prompt in all its variants, compared with the original, approved version and not only with the last one, so that many small steps become visible; code lets only approved variants run (ch. 11a); the attack tests are unknown to the agent; the number of rejected attempts is shown; and the version can be rolled back. Rights stay in code, so that an approval by mistake has a limited effect.
    - What the agent learns in operation goes into memory with its own rules (10) and not into its instructions.
15. **"Unbounded agent".** The design says what the agent should do but not how much of anything it may use. No limit is planned for any resource, because the agent "will finish when it is done".
    - It concerns every resource, not only money: tokens and cost, steps and running time, tool calls, repetitions of the same action, computing power, memory and storage, messages sent, amounts paid.
    - The difference to a vulnerability: if one limit is missing or set too high, that is a gap that a setting closes. The anti-pattern is that limits do not occur in the design at all. Then nobody has asked what a normal run looks like, and nobody can tell an unusual one from it.
    - Leads to: runaway agents, denial of wallet and repeated effects (ch. 8); every other weakness causes more damage, because nothing stops it.
    - Instead, the principle: limits are part of the agent's role. For every resource the design states the normal value, the limit, and what happens when it is reached: stop, slow down or ask a person. A resource without a stated limit counts as a gap in the design. Code outside the agent enforces the limits; the techniques (quotas, rate limits, detection of repetition) are in ch. 8.
16. **"Shared resources with critical functions".** The agent uses the same external accounts, quotas, queues or databases as functions that must not fail. It is tempting because the account already exists and one contract is cheaper than two.
    - Leads to: a failure of the agent becomes a failure of the application. A constructed example: an agent sends too many emails, the provider suspends the application's account, and from then on no login codes and no password resets arrive. Users cannot log in, although nothing is wrong with the login itself. Amazon SES, for example, pauses sending for the account when bounce or complaint rates stay high, and reports no event for it; the status has to be queried ([AWS](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/faqs-enforcement.html)).
    - What sets the failure off is a separate question: a loop without limits (ch. 8), an attack, or a mistake by a person. The chain is therefore not specific to agents. An agent makes it more likely, because it repeats a mistake at machine speed and without noticing.
    - Instead, the principle: segmentation by importance. A failure of the agent stays with the agent. It has its own account, its own key and its own quota; login codes and password resets go through a separate account, better a separate provider. The same applies to payment, SMS and model providers, and to shared databases and queues.
    - The question for every shared resource: what else stops working when it is blocked or exhausted? For a function that must not fail, a second way is ready.
How the first four differ: the "god agent" is about rights, the "Swiss Army knife" about the set of tools, the "open-ended tool" about the design of one tool, the "open-ended agent" about the task and the answers. They often occur together, but repairing one does not repair the others. An agent with the user's rights and a single tool still harms that user if the tool executes any SQL; and narrow tools do not help if each of them runs with administrator rights.

##### In the way of working

Two practices are not part of the architecture but of the process in which it arises. They can produce any of the entries above.

17. **"Deferred security".** Security is postponed to a later phase: "it is only a prototype", "only a demo", "only internal". Access is widened and checks are switched off so that nothing gets in the way. The demo succeeds, the same system goes to users, and the later phase does not come, because nobody remembers which rights were temporary and removing them might break something.
    - The excuse is the core of the anti-pattern. It suspends any requirement without anybody having to decide that the risk is acceptable.
    - What is postponed tends to stay postponed. Veracode reports that 82% of organizations carry security debt, that is, known flaws that have stayed open; critical debt means risky flaws older than a year ([Veracode, 2026](https://www.businesswire.com/news/home/20260224526703/en/Veracode-2026-State-of-Software-Security-Report-Reveals-Four-Out-of-Five-Organizations-Are-Drowning-in-Security-Debt); a vendor of security testing, so read the figure with care). "Never" would be too strong: about 57% of the shortcuts that developers themselves marked in code were removed at some point, according to earlier work cited by [Zampetti et al.](https://aserebre.win.tue.nl/MSR2018-Fiorella.pdf), often only because the surrounding code was deleted.
    - Why protection is postponed more easily than features: a missing feature is noticed by every user, a missing check by nobody until it is exploited. Nothing creates pressure to catch up.
    - Leads to: any of the other anti-patterns, created by accident instead of by decision: a "god agent", an "open-ended tool", an "unbounded agent". The mistake lies in the process, not in one component.
    - Instead, the principle: a prototype stays a prototype. It is built, shown, and then deleted or reworked; it never becomes the product by default. "It is only a prototype" is not accepted as a reason for a missing protection in anything that real users or real data touch.
    - The nature of a prototype is enforced, not promised: a separate environment with synthetic data, no production credentials and no connection to production systems, a closed circle of viewers, and a shutdown date after which the environment is removed automatically. Within these walls the rules may be looser, because there is nothing to damage.
    - The way to production starts with the design (ch. 12a), not with the demo. What was learned is carried over; code is carried over only through the same review as new code; rights are never carried over and are requested from zero. A review against this list is a condition for release.
    - The opposite as a way of working: security-driven development (ch. 11).
18. **"Security as an add-on".** Developers, project managers and product owners treat security as something external: a layer over the finished product, the job of another team, or an event such as a yearly audit. The rest of the time everybody attends to their own work.
    - The difference to "deferred security": there the work is postponed, here it is done, but beside the product. The boxes are ticked and the architecture stays as it is.
    - Leads to: protection that cannot repair the design. A filter in front of a "god agent" leaves a "god agent"; an audit describes one day (ch. 2). Every feature between two audits is decided without the question of how it can be abused.
    - Instead, the principle: security-driven development (ch. 11). Security is a property of the design from day one and part of every decision afterwards. Specialists help and check, but the team that builds the system is responsible.
    - This does not argue against layers. Defense in depth needs several of them; the mistake is to rely on a layer in place of a sound design.

#### Coding agents

A coding agent needs the shell, broad file access and freedom to choose its steps. "Open-ended tool" and "Swiss Army knife" are therefore not anti-patterns here but working conditions, and the limits come from the environment (ch. 13). Different does not mean harmless: the agent reads strangers' text too, may find credentials on the developer's machine, and its code ends up in production. Its anti-patterns are:

1. **"Agent with the developer's whole identity".** It runs in the developer's own account, with the SSH keys, cloud logins, mail and browser sessions found there. Instead: a separate environment that holds only the repository and what the task needs.
2. **"Path to production".** The agent can reach production data or deploy by itself. That a developer's agent has no production access is a condition to be enforced, not a fact to be assumed: the Replit agent deleted a production database during a coding session ([Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)). Instead: test data only, and a way to production that leads through review and CI.
3. **"Shell without a sandbox".** Commands run directly on the machine, with open network access. Instead: a sandbox with an allowlist of hosts.
4. **"Unreviewed merge".** What the agent writes reaches the main branch without a person or independent checks. Instead: a protected branch, review, and tests the agent cannot weaken (ch. 4a).
5. **"Trusted repository content".** Configuration, hooks and instruction files from a cloned project are loaded automatically. Instead: nothing from a foreign repository is active until somebody has approved it.

"Agent keymaster", "gift horse", "self-modifying agent", "approval avalanche", "unbounded agent" and "shared resources with critical functions" apply here as well.

#### Operations agents

An agent that administers systems combines the worst of both: the "open-ended tools" of a coding agent and the production access of an application agent. It should follow the rules for application agents: reading and diagnosing separated from changing, changes only through predefined procedures, a person before anything irreversible. Giving it an administrator's shell is the "god agent" and the "open-ended tool" in one. Logs and alerts are untrusted input if outsiders can write to them (ch. 13 and 16).

When one agent changes its role, for example a coding agent that is asked to "quickly fix it on the server", the rules of the stricter class apply from that moment.

#### Using the list

Decide first which class the agent belongs to, then go through its part of the list in the design review, and give it to the coding agent as review criteria (ch. 11b). For each entry that applies, either fix it or record who accepted the risk and until when.

### In practice

#### Architecture: how to plan it

- Closed tools and closed agents: operation, steps and results are fixed by the design.
- Rights are derived from the user, not from the convenience of the agent.

#### Tools: what enforces and checks it

- [Semgrep](https://semgrep.dev/docs/writing-rules/overview) with rules for `eval`, `exec`, SQL built from strings and tools without an output schema.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) for third-party MCP servers and skills; [OSV-Scanner](https://google.github.io/osv-scanner/) for known vulnerabilities in dependencies, on every update and regularly for what is installed.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns tools and agents (how to use them: ch. 11b):

```
- Do not create a tool that accepts SQL, a command, code, any URL or an instruction for another agent.
- Do not return raw pages, exception texts or free text from a tool. Define an output schema; use error codes.
- Do not give a tool a free-text field without marking it as untrusted and naming who reads it.
- Do not let an agent act with rights its user does not have.
- Before you finish, go through the list in this chapter and name every entry that applies to your change.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Which entry of the list applies to this change, even if it works?
- If a colleague had to abuse this tool, what would they send to it?
- Was something postponed "for now"? Who decided that?
