---
title: "Secure architecture: designing an agent application from scratch"
chapter: "32"
part: "Part V. Secure architecture and principles"
---
# 32. Secure architecture: designing an agent application from scratch

The other chapters start from a risk and end with a defense. This one starts from an empty repository: how to structure an application with agents, its code and the work on it, so that as few risks as possible arise and the remaining ones stay contained.

## Do you need an agent at all?

This is the first question of the design, and it is often skipped. "We are building an agent" is then the beginning of the project and not the result of a consideration. A better beginning is: what is the task, and what would an agent do in it that a simpler solution cannot do?

The question matters for security because an agent is active. A direct call to a model is a request and an answer, and then it is over. An agent works over many steps and sometimes for a long time. It looks at each result, adapts the next step to it and tries another way after a refusal. This is what makes it useful, and it is also what an attacker gains. With a direct call, one planted text can falsify one answer. With an agent it can steer everything that follows, and the agent looks for the way around an obstacle by itself (cases: ch. 18 and 28).

A direct call is not free of risk either. Its answer can be falsified, and the data that was sent lies with the provider. With an agent these risks remain and others are added: misused tools, a hijacked goal, borrowed rights, poisoned memory, errors that continue over several steps. OWASP keeps a list of its own for agents beside the one for applications with language models (both in ch. 4).

Three solutions, from the simplest to the most demanding:

| Situation | Solution | Example |
| --- | --- | --- |
| The steps are known, and no language has to be understood | Ordinary code | An authority calculates a fee from the data of a form |
| The steps are known, but language has to be understood | Code with single calls to a model, which returns fixed fields | An insurance company sorts incoming letters by subject; the code decides where each one goes |
| The steps cannot be known in advance, because each depends on what the previous one has found | An agent with narrow tools of its own | An IT department has the cause of an unusual fault searched for in several systems, with read access |

The first solution that does the job is the right one. The use case has to justify the agent, and not the other way round. If it can be covered by a direct call to a model, called a completion in many interfaces, this is the better choice for security: there are fewer places at which an attacker can start and fewer things he can set in motion. There are no tools that could be misused, no memory that could be poisoned, and no series of steps that could be steered. Above all, there is no internal intruder in this application: an agent of one's own that is turned by an attacker and then works inside with its own rights (ch. 18). A model that only answers cannot become one, as long as the program checks the answer before using it. Intruders from outside and agents elsewhere in the company, for example on developers' computers, are not affected by this. Two makers of models, who would profit from more agents, advise the same restraint. Anthropic recommends starting with the simplest solution and using fixed courses in code for well-defined tasks ([Anthropic](https://www.anthropic.com/research/building-effective-agents)). OpenAI advises checking first whether the task really needs an agent, because otherwise an ordinary program may be enough ([OpenAI](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)).

Four questions help with the decision:

- Can you draw the steps on a sheet of paper? Then code can execute them.
- What does the agent have to decide by itself, and what happens if it decides wrongly? If nobody can name such a decision, no agent is needed. If a wrong one cannot be reversed, a person has to decide.
- Who writes to it or supplies the texts that it reads? The more strangers, the higher the price of its freedom.
- Would you still build it if you had to operate, watch and secure it for years?

There are good reasons for an agent: tasks with many unforeseeable cases, rules that can hardly be written down completely, searches in which each finding determines the next step. "An agent is simply better" is not among them. Better at what, and compared with what? The sentence becomes a reason only when it names the task and the simpler solution that was tried and did not suffice, for example: "The fixed course recognizes the subject of seven out of ten letters, the other three need a search in several systems." Then it can be examined, and often it turns out that only this remainder needs an agent. "Everybody is building agents now" is no reason either. It says something about the market and nothing about the task, and the others do not answer for the damage in your system. Nor is "the coding assistant works so well" (ch. 20, "dev harness in prod"). The decision also need not cover the whole application. Often one step needs an agent, and the rest remains ordinary code.

One caution applies to the simpler solutions: their advantage is lost if the program carries out the answer of the model unchecked, for example runs it as code or as a database query. Then there is no agent, but the model acts all the same.

## Outline

### Starting point

- Assume that the model will at some point do what an attacker wants, or make a serious mistake by itself. The architecture decides what happens then. General-purpose agents are unlikely to give reliable guarantees with current models, while application-specific ones can be secured through system design ([Beurer-Kellner et al.](https://arxiv.org/html/2506.08837)).
- Scope: agents that run in production as part of an application. Coding agents have different working conditions and their own chapter (ch. 33); how the classes differ: ch. 20.
- The model proposes, code decides. Everything below follows from this sentence.
- Trade-off: the design costs flexibility and development time. How strict it has to be depends on what the agent can damage; a read-only assistant over public documents does not need all of it.

### Order of the design decisions

1. **Is an agent needed at all?** The first section of this chapter. A step without a model cannot be hijacked by an injection.
2. **List the harm first.** What must never happen (money sent to a stranger, customer data disclosed, records deleted)? Each item becomes a rule in code and a test.
3. **Draw the data flows.** For every source: who can write to it. For every store: who may read it. For every tool: what it changes and where it sends data. The three trifecta links and the state-changing tools become visible here (ch. 4).
4. **Cut into narrow agents along these lines**, so that reading strangers' text, holding private data and acting are separate. Choose the pattern for each one (ch. 23).
   Every agent gets a clear role. For each one, write down its task, its rights, what it reads, the possible results and the limit for every resource it uses; a result outside this list is rejected by code (ch. 20, "open-ended agent").
5. **Define the tools**, one operation each, with narrow arguments (ch. 20, "open-ended tool").
6. **Place the checkpoints**: policy check, human confirmation, limits.
7. **Only then write prompts.** If the design is safe only with a perfect prompt, go back to step 3.

### Reference architecture

| Component | Task | Contains a model | What it must not do |
| --- | --- | --- | --- |
| Entry point | authenticates the user, attaches identity to the request | no | pass on a request without identity |
| Orchestrator | a graph in code: which step follows, which tools exist in it | no | let a model add steps outside the graph |
| Reader (quarantined) | turns strangers' text into fixed fields | yes, without tools | return free text to the planner |
| Planner | proposes an action with arguments | yes | execute anything |
| Policy check | allows, rejects or asks for confirmation | no | accept a reason given by a model |
| Tool service | checks the user's permissions and limits again, then acts | no | trust the caller |
| Confirmation page | shows the real values from the server | no | show the model's own summary as fact |
| Egress gateway | the only way out: allowlist of destinations, label check | no | have a bypass |
| Audit log | append-only record of request, decision and effect | no | be writable or readable by the agents |

- Path of a request: entry point → orchestrator → reader (if strangers' text is involved) → code validates the fields → planner → policy check → confirmation if required → tool service → egress gateway if something leaves the system. Every stage writes to the log.
- The check happens twice on purpose, in the policy check and in the tool service. OWASP calls for authorization in the downstream system instead of relying on the model ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)), and the second check still holds if somebody calls the tool by another route.
- Small applications can run several components in one process. What matters is that the boundary exists in code and that the credentials are separate: the process that runs the model does not hold the keys of the tool service.

### Structure of the code

- Separate directories, and ideally packages, for agents, tools, policy and orchestration. Policy and the inventory have their own owners (CODEOWNERS).
- Agent code cannot import the database client or an HTTP client; it reaches the world only through the tool interface. A lint rule in CI enforces this.
- Every tool is registered in one place with a schema for its input and one for its output, its labels (reads strangers' text, sees private data, sends or changes something), its limits and the steps in which it is allowed. An unregistered tool cannot be called.
- Prompts are versioned files under review, without secrets and without rules that exist nowhere else.
- The model provider sits behind one interface, so that logging, limits and a change of model happen in one place. A new model version goes through the attack tests like a dependency update.

### Building blocks that do not add up to a trifecta

The goal is an architecture in which a new agent cannot complete the lethal trifecta (ch. 4) by accident. Checking after every change (ch. 36) finds the problem; these principles make it less likely to arise.

**Principle 1, the agent decides and the tools have the access.** The process in which the model runs holds as little as possible: no secrets, no network, and private data only where the task requires it. Everything else lives in tools, that is, in ordinary code outside of the agent. The starting question is not "what do we forbid?" but "what does this agent need for its work?", and the answer is usually short.

| What | Where it lives | What the agent keeps | What still gets through |
| --- | --- | --- | --- |
| Secrets | In the tool service or a proxy; better still no permanent secret at all, but a workload identity, with which a program proves who it is (ch. 28) | Nothing | Misuse of what the tool permits |
| Network | In the tool. Each tool knows its own destination and its own account | Local connections to its tools and to the entrance through which the model is called, also when the model is hosted elsewhere. No name resolution to the outside | Data hidden in the arguments of a call, for example in a search query |
| Private data | In the tool, wherever the task allows it | A result or a reference instead of the content | Conclusions drawn from results; data that the agent has to read after all |

- This applies to the harness as well: one that was made for developers brings files, commands and network access along. For an application a harness that begins without tools is the better start (ch. 15).
- An existing or ready-made agent is brought closer to this principle by hardening: everything the task does not need is removed, step by step and with a test (ch. 26).
- The network rule is enforced from outside, by the firewall or the network settings of the container, and not by a setting that the agent could change. New and unknown ways out then lead nowhere, because there is no connection they could use.
- For private data there are three levels. The strictest one that the task allows is chosen:
  1. *The tool answers the question.* The agent asks "may this order be returned?" and receives yes or no with a reason code, not the customer's record.
  2. *The agent moves a reference.* It works with "address of customer 1", and code inserts the real value at the end. The idea comes from the Dual LLM pattern, where the controlling model handles only names of variables ([Simon Willison](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/); ch. 23).
  3. *The agent reads the content,* because it has to understand it, for example to summarize a letter. Then only the necessary fields are loaded, with the rights of the user, and the rules of the trifecta apply in full.
- Moving an ability into a tool does not remove it. If the agent chooses the arguments freely, a tool with network access is still the agent's way out, and the trifecta is complete as before (ch. 4). What is gained is a place at which code can decide. So the tool fixes the destination and the account, limits the arguments to narrow fields, and checks the user's permissions itself, as OWASP demands ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)).
- The separation has to be real: the tool runs as a process of its own, under a different user or in a different container, otherwise the agent reads the tool's memory or files (ch. 28). Anthropic describes the same construction, an agent without a network interface of its own that reaches the outside only through a proxy which adds the credentials ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)).
- Cost: every new destination needs a tool or an entry in a list, and the tools become the most valuable target in the system. This principle is meant for agents in applications, and there it can be applied strictly. An agent whose work consists of exploring, such as a coding or research agent, cannot be cut this narrowly. For it, the list of destinations and the separation of reading and acting carry more weight.

**The call to the model is a way out too.** An agent without a network of its own still has to reach its model, and with a hosted model this one permitted connection can lead further than expected.

- Providers offer tools that run on their own servers: web search, opening pages, running code, connecting to MCP servers. Whoever sends the request switches them on by a field in it. The provider then opens the connection: with Anthropic the fetching of pages runs there ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)), and both Anthropic and OpenAI connect to an MCP server whose address stands in the request ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector), [OpenAI](https://developers.openai.com/api/docs/guides/tools-connectors-mcp.md)). The firewall around the agent sees only the permitted connection to the provider.
- What makes this dangerous is the false sense of security. The team has closed everything within its own infrastructure and considers the system sealed. It overlooks the ability at the provider because it has never used it or does not know that it exists. So part of the design is the question what each permitted service can do in our name, and not only what we use it for.
- There are two cases, and they need different controls:
  - *The tool is switched on on purpose.* Then an injected text can make the model use it, and data leaves in a search query or in the call to an MCP server. Anthropic itself warns against opening pages where untrusted text and sensitive data meet ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)).
  - *The tool is not switched on.* The model cannot change this by what it writes, because the request is put together by the program around it. But whoever controls that program, or can run commands in an environment that reaches the provider, sends a request of their own with any tool, any MCP address, or the key of a foreign account (demonstrated, ch. 27, [Johann Rehberger](https://embracethered.com/blog/posts/2025/claude-abusing-network-access-and-anthropic-api-for-data-exfiltration)).
- What to do (our own recommendation):
  - All calls go through a gateway outside of the agent. It builds the request anew from permitted fields, instead of removing forbidden ones, because providers keep adding new fields. Tools on the provider's side, MCP addresses and files given by an address are not among them unless somebody has approved them.
  - The gateway inserts the company's key and discards any other. It permits only the paths that are needed, for example the one for messages and not the one for uploading files.
  - Ready-made gateways exist; Anthropic names LiteLLM as one that inserts credentials ([Anthropic](https://code.claude.com/docs/en/agent-sdk/secure-deployment)). Whether a product also rejects unknown fields and tools has to be checked and tested, and not assumed. The gateway is a component like any other: LiteLLM itself was the target of a supply chain attack in March 2026 (ch. 4).
  - The same is switched off a second time at the provider, where this is offered. In Anthropic's console, for example, an administrator can disable the fetching of pages ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)), the connection to MCP servers ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)) and images given by an address ([Anthropic](https://platform.claude.com/docs/en/build-with-claude/vision)); the latter two are on by default. The two layers complement each other: the gateway also covers foreign accounts, the setting also covers requests that bypass the gateway with the company's key.
  - If the agent needs a search, it gets one as a tool of its own, which checks the query. If the provider's search is used all the same, it runs in a step that has no private data (ch. 24).
- What remains: the provider sees everything that is sent to the model. That is a question of the contract and of which data is sent at all (ch. 27). A model that you run yourself avoids this, but brings duties of its own (ch. 19).
- Test it: send a request with a web search and one with an unknown key from the agent's environment. Both must fail. Repeat this when the provider brings out a new version of its interface.

**Principle 2, isolation by default.** Agents have no access to each other, and a new one starts with no connections.

- Each part of the application has its own identity, credentials, storage, memory and network rules. An agent that is not connected to the others cannot supply the missing link for them.
- A connection is opened explicitly, in one direction, and leads through code: a message with a fixed schema, checked by a deterministic gateway, not a conversation between models. Such a gateway needs the schema: fixed rules can check fields, but not the meaning of prose (example below, "Messages between agents").
- The gateway helps only if the format is narrow: a number, an ID, a value from a list. A single free-text field, for example "summary", carries an injection or private data through a perfectly valid message.
- What breaks isolation unnoticed: a shared database, shared memory, a shared service account, a common log that another agent reads, a person who copies text from one agent to another. Two agents that write to and read from the same table are connected.
- Isolation prevents a trifecta between agents, not inside one. A new agent that has all three links by itself is dangerous even with no connections, so each agent is checked on its own first.
- Cost: more components, and more interfaces to maintain. Separate by data and purpose, not by every function.

**Principle 3, at most two links per component.** Each agent declares in the inventory (ch. 36) which of the three it has. Code refuses to deploy one that declares all three. A component with two links is still able to do damage (ch. 4, operational harm).

**Principle 4, labels travel with the data.** This is information-flow control, and it covers the connections that isolation has to leave open.

- Every value carries where it came from and who may read it; whatever is derived from it inherits the labels. CaMeL implements this in an interpreter that tracks dependencies between values and checks a policy before each tool call ([Debenedetti et al.](https://arxiv.org/abs/2503.18813); ch. 23). Fides from Microsoft tracks confidentiality and integrity labels and enforces policies deterministically ([Costa et al.](https://arxiv.org/abs/2505.23643)).
- Without such an interpreter, assume the coarse version: everything a model writes inherits the labels of everything in its context, because nobody can tell which part influenced the output.
- Two rules at the point of action: private data goes only to recipients who may read it; a consequential action does not run if untrusted data influenced it, unless a human confirms.
- The rules sit at the exit, so they hold for an agent added later as well, provided that it has no way out except through the checkpoint.
- Only code that enforces a narrow format may remove a label, never a model.
- Limits named by the CaMeL authors: somebody has to write and maintain the policies, side channels remain, and attacks that only change the text of an answer are out of scope ([Debenedetti et al.](https://arxiv.org/html/2503.18813)).

**How the principles fit together:** moving access into the tools creates the places where code can decide, isolation reduces the number of connections, the two-link rule limits each component, labels control what flows through the connections that remain. None of them replaces the check when the system changes.

### Messages between agents: fields instead of text

Principle 2 opens a connection between two agents only as a message with a fixed schema. This section shows what such a message looks like and what it achieves. It applies to agents in applications whose tasks are known in advance.

An agent in a shop handles refunds and receives its orders from the agent that talks to the customers. If the two talk in prose, it gets "refund customer 123 the amount of order 345, because the shoes did not fit". With a fixed format it gets this:

```json
{"action": "refund", "customer_id": 123, "order_id": 345, "reason": "does_not_fit"}
```

No protocol for agents is needed for this; a simple JSON object with a schema is enough. The same works for an appointment in a hospital or a change of address at a public authority.

#### What code checks

Code intercepts every input of the agent before the model sees it, and checks it in two steps.

- *The form.* The action and the reason come from a list, the numbers are numbers, nothing is missing and nothing is added. JSON alone does not achieve this, the schema has to be strict. In JSON Schema, for example, additional fields are permitted and listed fields are optional unless the schema says otherwise (`additionalProperties: false`, `required`; [JSON Schema](https://json-schema.org/understanding-json-schema/reference/object)). Without that, a field "note" with an instruction passes.
- *The content, against the database.* The customer matches the login of the original request and has an active account. The order exists, belongs to this customer, is paid and has not been refunded yet. The amount comes from the order and not from the message, and the money goes only to the payment method with which the order was paid.

#### How strict is strict enough?

The protection depends on two things: how narrow the fields are, and how strictly they are checked. An instruction in plain text does not pass the validation of a narrow field. In a wide one it passes, although the message is valid JSON. The question for every field is therefore: could a sentence stand in it?

| Field | Example | Could an instruction stand in it? |
| --- | --- | --- |
| Free text | "comment": any text | Yes, of any length |
| Text with a length limit | "note": at most 200 characters | Yes, a short sentence is enough |
| Text with a pattern | "postcode": five digits | Hardly, if the pattern permits no words. A pattern for names does permit words |
| Number or identifier that has to exist | "order_id": found in the database | No. A wrong value is still possible |
| Value from a list | "reason": one of five | No. A wrong choice is still possible |

The widest field decides, not the average. Four closed fields and one comment are an open message.

The check has degrees too. A format that is only described in the prompt is a request. A model that is made to produce valid JSON keeps to the form, but it can still write a sentence into a text field. Only code that rejects a message enforces anything. It rejects and does not repair: whoever drops unknown fields silently or turns a wrong value into the nearest valid one hides the attempt, and it does not appear in the monitoring. The rejected text goes into the log and not into the error message that the next model reads, otherwise the instruction arrives by that way.

With the lower rows of the table, an attacker who wants to lead an agent away has only structured values left. They have to learn the commands and the checks behind them, and even then find a combination of permitted values that does harm. That is much more work, but the design does not rely on their not knowing it (see "Where the protection ends").

Whoever does not know the checks can guess them: a deceived agent sends one variation after another and learns from what is rejected. This leaves traces. Agents of the same system know their format, so rejected messages between them are rare, and a series of them is a red flag. A single one may be a mistake of the model or an error in the program. Suspicious is a pattern: the same agent changes one value after another, tries order numbers in sequence, or meets a different check each time. Three measures go with it. The answer to a rejected message is always the same code, so that there is nothing to learn from it. After a small number of rejections, code stops the run and does not wait for a person to read the alert. And the alert names the conversation or the document with which the run began, because that is where the instruction probably came from. What gets through is a patient attacker who spreads the attempts over many conversations; therefore rejections are also counted for each agent and customer over a longer time (ch. 35).

#### What this achieves

- *Planted instructions do not travel.* An attacker often cannot reach the agent that has the interesting right. So they plant a sentence with an agent that reads foreign text and hope that it is passed on until it arrives at the one that can carry it out. In a chain of free text every agent is a carrier. A command from a list, numbers and identifiers leave the sentence no field, and the chain breaks at the first handover.
- *A deceived agent does not decide.* The design may assume that the sending agent is entirely in the attacker's hands and writes perfect JSON. It still achieves only what the rules permit for this customer, because the decision lies in code that no text can persuade.
- *Repeated and forged messages mostly fail.* The same refund sent a second time is rejected, because the order has already been refunded, even if the message is genuine. A forged message still needs a real order in the right status. And if the money can only go back to where it came from, a stranger gains hardly anything.
- *Gates and monitoring get something to hold on to.* A rule such as "refund, amount up to 100, order belongs to this customer" gives the same answer every time, and twenty refunds in an hour can be counted (ch. 35). In prose the same request can be phrased in any number of ways.
- *The task has edges.* An agent that receives orders with fixed fields and returns a status from a list has little opportunity to leave its task. Other agents cannot draw it into a conversation, each order starts with a fresh context, and a poem is not a valid result: code rejects it, and nobody else reads it. The input alone does not achieve this. A model can wander off in its own steps even after a perfect order, so the output has to be closed too, and the number of steps limited. That this reduces drift is our conclusion from the way it works; the effect has not been measured (ch. 9, "Goal drift").
- *The tool can compare the action with the order.* Checks in the tools are necessary in any case, but alone they answer only "is this permitted?" and not "was this asked for?". A structured order gives them something to compare with. If the order says "refund order 345", code hands this number to the tool service as well, past the agent, and the tool rejects a refund for order 346, although it would be permitted for this customer. With an order in prose, code cannot make this comparison. It covers actions through tools; what the agent writes in its answer has to be limited by the closed output.
- *Developers have to decide early.* Whoever defines a message writes down which commands exist, which values are allowed and who may send them. The question "what is permitted here, and what is not?" is answered while writing the code and not after an incident, and it becomes visible where the validators belong: at every handover. With free text the question never comes up, because everything works in the demo. This is security-driven development on a small scale (ch. 29).

#### Why not simply a model that checks the text?

With prose, even simple questions become difficult: which order is meant, which amount, is this a request or a quotation? A developer who has to check this soon says, with good reason, "here I need a model". But this judge reads the same text, and whoever has mixed an instruction into the refund request can address a sentence to the judge as well. The mistake was made one step earlier, when free text was allowed as a message.

A model may translate, but it must not decide. At the beginning of the chain it turns the customer's sentence into the object with fixed fields. If it is deceived, the code still rejects a stranger's order or a refund already made. If a judge is deceived, the result is an approval. As an additional layer, for example to notice suspicious texts, a judge is useful (ch. 35); it is not the last word.

#### Where the protection ends

- *The format has to be real.* A schema with one text field "message", or one that a framework has derived from a function without anybody reading it, looks like a format and has decided nothing.
- *No way around it.* A shared memory, a common file or a ticket that both agents read leads past the gate. So does what the agent fetches for itself: if it reads the comment on the order, free text is back. Such a field is left out or goes to a reader without tools (ch. 23).
- *A format proves no origin.* It makes forging somewhat harder, but it can be learned from public code, error messages or the agent itself (ch. 11). The design assumes that the attacker knows it. Genuineness comes from authentication between the agents and from messages that are signed and protected against replay (ASI07, ch. 4).
- *The message is built by code.* If the receiver searches a text for something that looks like a message, an email with a correctly written command is enough. Code outside the model builds the message and sets the sender and the user itself.
- *Check and booking are one step.* Otherwise two identical messages that arrive at the same moment both find "not yet refunded" (idempotency, ch. 25). Actions that use nothing up, such as "send the customer a message" or "credit 10 euros as a gesture", can be repeated without any contradiction in the database; there the message needs an identifier that is accepted only once.
- *What satisfies every rule gets through:* a permitted refund that the customer did not want, another order of the same customer, a false reason, and whatever nobody has written a rule for. Against this rest help limits, and a confirmation by the customer or an employee for large or irreversible actions (ch. 24).

#### Cost, and when text remains

For a task that is known in advance the agent loses little: it gets the same information, only in fields, and can still think, look things up and phrase an answer. This is our own reasoning and not a measurement. The price is that the format has to be maintained, and that the agents can no longer settle unforeseen cases among themselves. Such a case goes to a person or becomes a new kind of message.

If the input is as closed as in the example, ask whether an agent is still needed at this point. Checking an order and paying back a known amount is often ordinary code, and the model is needed only at the beginning.

Where the task itself is open, for example research or work on program code, fixed fields cannot express it. There free text remains, and the protection lies in few rights, separation and the environment (ch. 24 and 33). Whoever already has agents that talk in prose does not have to rebuild everything at once: every tool call has arguments, and the tool can check them from the first day. That is one place for checks instead of two; the gate before the agent comes next.

### Ways to limit what an agent does

A closed agent (ch. 20) needs several kinds of limits, because each one stops something different. In the order of a request:

| Limit | What it stops | How reliable |
| --- | --- | --- |
| Prompt: role, task, what to refuse (ch. 30) | most accidental departures from the task | probabilistic; an injection can override it |
| Topic check: does the request, and later the answer, belong to the task? | use as a general assistant, some injections | probabilistic, but independent of the main model |
| Tools per step: only the tools of the current step exist (ch. 24) | actions that do not belong to the step | enforced by code |
| Limits on steps, time and cost | loops, slow drift from the task | enforced by code |
| Fixed format of the result | anything that is not a permitted result | enforced by code, as far as the fields are narrow |

- The prompt comes first because it is cheap and makes the agent behave well in normal cases. It must never be the only limit for anything that causes harm.
- The topic check interrupts a conversation that leaves the task:
  - A separate small model without tools assigns the request to a topic from a fixed list, with "other" as one of the entries; code decides what happens next.
  - "Other" gets a prepared answer, not one from the main model. After several in a row the session ends or goes to a person, and the event is logged, because it can be an attempt to probe the agent.
  - The answer is checked as well: a conversation can start on topic and end elsewhere.
  - It makes mistakes in both directions. An angry or unusual customer request must not end in a dead end, so there is always a way to a person. An attack phrased on topic ("refund my order, the limit does not apply to me") passes the check; tools and code have to stop it.
- Rule of thumb: the probabilistic limits keep the agent useful and reduce the number of attacks that get through; the limits in code decide how much damage is possible.

### Order of the work

1. Start with a read-only version: no state-changing tools, synthetic data, no way out.
2. Build the policy check, the log and the kill switch before the first tool that changes something, not after it.
3. Add one ability at a time, each with the questions from ch. 21, a new attack test and a run of the trifecta check (ch. 36).
4. Let state-changing tools first run in dry mode: the action is planned, checked and logged, and a person compares it with what should have happened.
5. Roll out with low limits and raise them on the basis of the logs.
6. Give the coding agent that helps to build the application the same rules (ch. 31).

### Example: a support bot with refunds

- Harm to prevent: refunds to the wrong person or above the limit, disclosure of other customers' data, promises outside the policy.
- Reader: gets the customer's email, returns order number, category and requested action from fixed lists. No tools.
- Planner: sees these fields and the current customer's order from the database, proposes `refund(order_id, reason_code)`. The amount is not an argument; the tool takes it from the order.
- Policy check: the order belongs to this customer, it is within the return period, it has not been refunded. Above a threshold an employee confirms.
- Tool service: checks the same again with the customer's permissions, applies a daily limit, pays only to the original payment method.
- Answer: amounts and deadlines are inserted from the database; links come from the backend. A commitment to the customer is an offer with a number, an amount and an end date that code creates and displays beside the conversation; a sentence of the agent is none (ch. 4, risk 7).
- What an injection in the email can still reach: a wrong category, or a refund that the customer is entitled to anyway. The damage is limited by design, not by the model's resistance.

### Review questions for a finished design

- Which single component, if fully controlled by an attacker, causes the greatest harm? Can it be split?
- Which rule exists only in a prompt?
- Where does free text cross a boundary between components?
- What stops the system at night when nobody is watching?
- What happens if the policy check is unavailable?

### In practice

#### Architecture: how to plan it

- The whole chapter; in short: the model proposes, code decides, access lives in the tools, and connections are opened explicitly.

#### Tools: what enforces and checks it

- [Import Linter](https://import-linter.readthedocs.io/en/stable/) (Python), whose contracts forbid agent code to import the database client.
- Network rules of the container or the cluster that close everything by default, and a test in CI that tries to reach an outside address from the agent's environment. It must fail.
- The trifecta check in CI, a script of your own that reads the tool inventory (ch. 36).

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns the architecture (how to use them: ch. 31):

```
- Do not import a database or HTTP client in agent code. Use the tool interface.
- Do not give the agent's process a secret or a network permission. If it needs an ability, propose a tool with a fixed destination and narrow arguments.
- Do not connect two agents directly or through a shared store. Propose a schema and ask.
- Do not switch on tools on the model provider's side (search, page fetching, code execution, MCP connections). Propose them as a new way out and ask.
- Register every new tool with its input and output schema, labels, limits and permitted steps.
- Before a change to agents, tools or data sources, write down the three trifecta links and the state-changing tools of every affected agent. If all three links meet, stop.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 31):

- Draw the data flow of the change. Does the drawing match the code?
- Which agent becomes more powerful through this change, directly or through another agent?
- Which rule of the change exists only in a prompt?
- Does the agent really need to see this content, or would a result or a reference be enough?
