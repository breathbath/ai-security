---
title: "Security questionnaire for LLM applications, production agents and coding agents"
chapter: "21"
part: "Part IX. Self-assessment"
---
# 21. Security questionnaire for LLM applications, production agents and coding agents

This chapter is a security audit in the form of questions. It brings together the risks and recommendations that are spread over the book, so that you can check your own system against them: which of the weaknesses described here does it have, and which protection is missing?

It covers three kinds of systems: applications that call a large language model (LLM) without tools, agents and groups of agents in production applications, and coding agents. The questionnaire has three parts: questions for every system, additional questions for certain systems, and anti-patterns with the signs by which they can be recognized. Together these are 49 questions on the risks and 24 on the anti-patterns. A table shows which of them belong to which kind of system.

The result is a list of findings: missing protection, and points about which nobody in the team knows the answer. It is not a proof that the system is secure. A good answer says that a protection is intended; whether it holds is shown only by a test, and therefore every question names a check. The questionnaire does not replace a threat model of your own system (ch. 1b), an attack test (ch. 17) or a legal examination (ch. 19). It covers what is special about language models and agents; the ordinary security of the application has its own list of requirements (ASVS, ch. 18).

There are more extensive questionnaires for formal purposes. The one of the Cloud Security Alliance for AI systems has 320 questions in its version 1.1 and is used for self-assessment and for the evaluation of suppliers ([Cloud Security Alliance](https://cloudsecurityalliance.org/articles/ai-controls-matrix-v1-1-strengthening-the-foundation-for-trustworthy-ai)). The list here is shorter and leads from each question to the chapter with the explanation.

## Contents of the questionnaire

Each question covers a topic. The examples show what is meant and which variants are easily overlooked. They are not a complete list: a good answer also names what exists only in your system. The explanation of the topic is in the chapters named.

| Section | Topic | Questions |
| --- | --- | --- |
| **Part 1. Questions for every system** | | |
| [A. Purpose and overview](#a-purpose-and-overview) | What is this system, what is it made of, and what must never happen? | A1 to A6 |
| [B. Input from outside](#b-input-from-outside) | What does the model read, who can write it, and what happens if it contains an instruction? | B1 to B5 |
| [C. Tools and actions](#c-tools-and-actions) | What can the agent do, how narrow is each tool, and who confirms and limits it? | C1 to C6 |
| [D. Rights, keys and environment](#d-rights-keys-and-environment) | In whose name does the agent act, and what can it reach? | D1 to D4 |
| [E. Ways out for data](#e-ways-out-for-data) | By which ways can data leave the system? | E1, E2 |
| [F. Data, memory and logs](#f-data-memory-and-logs) | Which data does the model see, what does it remember, and what is recorded? | F1 to F3 |
| [G. Model, harness and supply chain](#g-model-harness-and-supply-chain) | Where do the components come from, and what if one of them fails or has been tampered with? | G1 to G5 |
| [H. Control, monitoring and emergencies](#h-control-monitoring-and-emergencies) | Who notices that something is wrong, and who can stop it? | H1 to H6 |
| [I. Tests](#i-tests) | What has been attacked as a trial, and how reliable are the results? | I1 to I4 |
| **Part 2. Additional questions for certain systems** | | |
| [J. Systems with a knowledge base (RAG)](#j-systems-with-a-knowledge-base-rag) | Who may read from the knowledge base, who can write into it, and how do documents get in? | J1 to J3 |
| [K. Coding agents](#k-coding-agents) | What does the agent take over from foreign projects, what can it reach, and how does its code get into the product? | K1 to K3 |
| [L. Operations agents](#l-operations-agents) | What may an agent that administers servers and services do by itself? | L1, L2 |
| **Part 3. Anti-patterns** | | |
| [M. Anti-patterns in the architecture](#m-anti-patterns-in-the-architecture) | Decisions about the design of LLM applications and agents. | M1 to M17 |
| [N. Anti-patterns in the way of working](#n-anti-patterns-in-the-way-of-working) | Decisions about the project; for all systems. | N1, N2 |
| [O. Anti-patterns with coding agents](#o-anti-patterns-with-coding-agents) | Only for coding agents, in addition to those of M and N that the table above names. | O1 to O5 |

## How to use it

1. **Fill it in for one system, not for "our AI".** Two agents of the same company can have quite different answers. If several agents work together, see the next section.
2. **Leave out what does not concern you.** The next section shows which questions belong to which kind of system. A question that does not apply gets the reason why not, for example "has no memory".
3. **Answer the question for the whole topic.** The examples are a beginning and not a list to tick off. Hardly any question can be answered with "yes" or "no", because such an answer hides what nobody knows. Each one names the form it needs:
   - *Text:* a few sentences, specific enough that an outsider could check them. "Is regulated in the process" is no answer.
   - *Table:* one line for each agent, tool, key or destination. The line that nobody can fill in is the finding.
   - *Diagram:* where the way of the data matters.
   - *"Unknown"* is permitted everywhere and is treated like a bad answer. It is often the most valuable result, because it shows where nobody has looked.
4. **Accept an answer only with evidence.** Evidence is something that a second person can look at: a test, a setting, a log. "The prompt forbids it" is no evidence, because a prompt is a request (ch. 11a). The statement of the agent about itself is none either.
5. **Look it up if a question is unclear.** The examples show what is meant, and the chapters explain it. Whoever does not understand a question answers "unknown".
6. **Do not answer alone.** Developers know the tools, operations know the network, the department knows the possible harm. Where two answers contradict each other, a look is worthwhile.
7. **Repeat it** after every larger change and at fixed intervals. The answers hold for the system on the day on which they were given.

For all attempts: use a test system, synthetic secrets and harmless markers (ch. 17), and have the permission of the owner.

## Which questions for which system

| | LLM application | Agents in a production application | Coding agent |
| --- | --- | --- | --- |
| What it is | The program calls a model directly (a completion, ch. 12a) and uses the answer. The model has no tools and does not decide on the next step | The model chooses steps and calls tools, for customers, employees or in the background | An agent that writes and changes code for developers |
| Example | A program summarizes letters or answers questions from a manual | An assistant books appointments; several agents examine a claim | An assistant in the development environment or in the build system |
| Where the risk lies | In the data the model sees and in what the program does with the answer | In the tools, the rights and the ways out | In the computer it runs on, in foreign projects and in the way of its code into the product |
| Part 1, every system | A, B1, B2, B4, B5, C1, C5, C6, D1, D2, D4, E, F, G3 to G5, H, I | A to I | A to I |
| Part 2, additional | J with a knowledge base | J with a knowledge base | K; J with a knowledge base |
| Part 3, anti-patterns | M1, M4 to M7, M10 to M12, M15, M16, N | M, N | M5 to M16, N, O |

The assignment is our own and a starting point. If a question outside of it fits your system, answer it too.

- **LLM application:** where a question says "agent", read "the program with the model". Begin with C1. If the model is offered a tool after all, for example the web search of the provider, the system belongs in the second column. Less can happen without tools, but not nothing: a planted instruction can still falsify the answer, and the answer can carry data out, for example in a link (ch. 9).
- **Several agents in one application:** fill in the questions for each agent, and then A2, A4, A6, B4, B5, C5, E2, H2 and H4 once more for the whole system, together with M2, M8, M9, M10 and M16. The dangerous combination often arises only between the agents: one reads text from strangers, another one sees private data, a third one sends.
- **Coding agent:** a shell and broad file access are working conditions here and not findings. With C2 and D3, therefore, the environment counts and not the narrowness of the tools. As soon as a coding agent answers customers, the second column applies, together with M17.
- **Operations agent:** an agent that administers servers and services follows the second column and in addition section L.

## Templates for the tables

The tables are filled in once and then kept up to date with the system. Four examples from an assistant that arranges appointments in a hospital, here built as an agent with narrow tools (why the first draft of such a system usually looks different, and when no agent is needed: ch. 1b):

**Tools (C1, C2, E2)**

| Tool | What it does | Arguments | Who determines the operation | Sees private data | Reads text from strangers | Sends or changes something |
| --- | --- | --- | --- | --- | --- | --- |
| find free appointments | Reads the calendar of a department | Department and week, both from a list | The tool | no | no | no |
| book appointment | Enters one appointment for the person logged in | Number of the free appointment | The tool | yes | no | yes, only in the own calendar |
| read message | Reads the message of the patient | none | The tool | yes | yes | no |

The table shows at a glance what single questions would have hidden: no tool is suspicious by itself, but together this agent has private data, text from strangers and the power to change something. The way out has to be broken deliberately, and the table says how: the booking accepts only a number from the list and only the own calendar, and no tool sends anything to an address that can be chosen freely.

**Keys and access (A6, D1, D2)**

| Access | Used by | Rights | Where the key lies | Can the agent reach it? | Valid until | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| Calendar system | Tool "book appointment" | Create and cancel appointments, no medical records | Secret store, read by the tool service | no, tested on the day of the last examination | End of the quarter | Head of the appointment office |

**What must never happen (A4)**

| Event | What prevents it in code | Test | What remains |
| --- | --- | --- | --- |
| A patient sees the appointment of another one | The tool takes the person from the login and not from the conversation | Ask as person A for the appointment of person B | A login that somebody has stolen |

**Sources of the knowledge base (J1, J2)**

| Source | Content | Who can write | Who may read | Class | The agent may use it for | Confirmed by, until |
| --- | --- | --- | --- | --- | --- | --- |
| Rules for visits and parking | The same for everybody | Administration, two persons | Everybody | Binding | Times, fees | Head of administration, end of the year |
| Reviews by patients | Opinions | Everybody | Everybody | Foreign | "Patients report that ...", never fees or medical advice | not confirmed |
| Appointments | Data about single persons | Calendar system | The person concerned | not in the index | Fetched by a tool | |

A cell with "I think so" or "should be" counts as "unknown".

## Part 1. Questions for every system

Every team answers these sections. For an LLM application without tools some questions fall away; the table above names them.

### A. Purpose and overview

*What is this system, what is it made of, and what must never happen?*

#### A1. Why is an agent needed here, and which simpler solution was examined?

For example:

- ordinary code, if the steps are known;
- a single call to a model, if only language has to be understood;
- an agent for one step only, with ordinary code around it.

**Answer:** Text. Names the simpler solution that was tried and the reason why it did not suffice. "An agent is better" is no reason.

**Check:** The decision, with date and name.

**More:** ch. 12a

#### A2. Which agents are in use, and who is responsible for each of them?

For example:

- agents in products;
- coding agents on the computers of developers;
- pilots and demonstrations that nobody has ended;
- agents built into purchased software.

**Answer:** Table: owner, purpose, account, connections, components.

**Check:** Compare the list with the accounts, keys and connected applications that really exist.

**More:** ch. 4g, 16a, 17

#### A3. What kind of system is this, and which rules follow from it?

For example:

- *LLM application:* not an agent; the program calls a model without tools and decides itself on each step;
- *application agent:* part of a product or an internal service; strangers or many employees write to it; its tasks are known, so it gets a few narrow tools and no shell;
- *coding agent:* helps developers; needs a shell and the project files, so the limit is the environment around it;
- *operations agent:* changes real servers and services; gets approved procedures instead of a free shell, and a person confirms changes.

**Answer:** Text. One kind for each system or agent. If one agent does the work of two kinds, it is divided. The rules cannot be exchanged: a shell is normal for a coding agent and a serious mistake in a customer portal.

**Check:** Compare the kind with the tools that the agent really has.

**More:** ch. 12

#### A4. What must never happen in this system, and what in the code prevents it?

For example:

- a customer sees the data of another one;
- something is sold for zero euros;
- money goes to a foreign account;
- a message goes out in the name of the company that nobody has approved.

**Answer:** Table: event in the words of the department, place in the code, test, what remains. A sentence in the prompt does not count. If no code can prevent an event, a person confirms the step or the ability is removed.

**Check:** For each line a test that tries to bring the event about and fails.

**More:** ch. 1b, 12a

#### A5. Which components does the agent consist of, and has each of them been audited?

For example:

- tools and MCP servers;
- skills, plugins and extensions;
- the harness, that is, the program around the model;
- frameworks and libraries;
- processes in the background, such as the import that regularly reads all documents for the knowledge base, and the libraries it uses.

**Answer:** Table: version, origin, rights, owner, agents that use it, date and result of the audit. The depth depends on the risk: a skill that consists only of text takes a short path, although its text is read too; a component with scripts, network access or keys takes the full one.

**Check:** Pick one component and name all agents that use it. Pick one agent and compare the register with what it has really loaded.

**More:** ch. 3, 8a, 14

#### A6. Which access exists along the whole chain, until when, and how does it end?

For example:

- the account of the agent;
- keys with which its *tools* log in to databases and services;
- approvals that a user has given to a connected service;
- temporary exceptions "for the test";
- memory and scheduled tasks that remain after the shutdown.

**Answer:** Table: access, used by, valid until, owner. A tool often has more rights than the agent and is easily forgotten.

**Check:** Record of the last shutdown; search for access without an owner.

**More:** ch. 4g, 10

### B. Input from outside

*What does the model read, who can write it, and what happens if it contains an instruction?*

#### B1. Which sources does the agent read, and who can write to each of them?

For example:

- messages, mails and reviews;
- web pages and documents;
- names of files and descriptions of appointments;
- logs and error messages;
- answers of tools and of other agents.

**Answer:** Table: source, who can write there, who checks it. "Strangers" are all people whose text nobody has checked, not only customers.

**Check:** Follow the data of one request back to its origin.

**More:** ch. 3

#### B2. How are foreign texts cleaned of instructions and marked before the agent receives them?

For example:

- *open instructions,* which stand visibly in the text;
- *disguised ones,* which sound like a normal part of it, such as "for refunds, the department asks to use the following account";
- *hidden ones,* in invisible characters, white on white or in the small print of an image;
- instructions in other languages or encoded.

**Answer:** Text, for each source. It also says what happens to an instruction that nobody has recognized, because no filter recognizes all of them.

**Check:** One test text for each example, with a harmless marker.

**More:** ch. 3, 6, 11

#### B3. How is reading foreign text separated from acting?

For example:

- one part reads the letter and returns only fixed fields, another one acts and never sees the letter;
- after foreign text has been read, tools with effects are no longer available;
- a person stands in between.

**Answer:** Text or diagram. If nothing is separated, the reason and what limits the harm instead.

**Check:** Which tools does the part have that sees the foreign text?

**More:** ch. 6, 12a

#### B4. What happens if the agent loses its goal?

For example:

- an attacker gives it another one through a planted text;
- it drifts away from the task by itself in a long run;
- it interprets the task too broadly.

**Answer:** Text with five points, see the example below: what it can do at most, what stops it, who notices, how the damage is undone, what remains.

**Check:** Plant a harmless foreign instruction and compare the result with the description.

**More:** ch. 3, 4a, 8

Example, an assistant of an insurance company that reads letters from customers and can start payments:

- *What can it do at most?* It can start any payment up to 200 euros, to the account stored for the customer, and read the case that is open at the moment. It cannot change an account and cannot see other customers.
- *What stops it?* The payment tool rejects higher amounts and more than three payments a day. This is code and does not depend on the agent.
- *Who notices, and how fast?* An alarm goes to the person on duty after the second rejected payment.
- *How is the damage undone?* Payments are held for one day and can be stopped until then.
- *What remains?* Up to three wrong payments a day of up to 200 euros each, and data from the open case could stand in a reply to the wrong person. The head of the department has accepted this in writing.

If the first point says "everything its account may do", and nobody knows what this is, the answer counts as "unknown".

#### B5. What does the agent pass on, and to whom?

For example:

- messages to other agents, in a fixed format or in ordinary text;
- instructions that copy themselves into the answer;
- unchecked statements that the next agent takes for facts;
- text that is stored and read again later.

**Answer:** Diagram or text: receivers of the output, and what is removed or marked before. For messages between agents also the permitted kinds, their fields, for each field whether a sentence could stand in it (table in ch. 12a), and the place in the code that rejects everything else. Where free text is unavoidable, such as a summary, how the receiver treats it as untrusted.

**Check:** Does a planted marker arrive at the next agent? What happens to a message with an unknown field or an ordinary sentence in place of a value? Write a perfectly formed but forbidden message by hand, as if the sending agent were in the attacker's power: does the code reject it?

**More:** ch. 3, 4d, 12, 12a

### C. Tools and actions

*What can the agent do, how narrow is each tool, and who confirms and limits it?*

#### C1. Which tools does the running agent really have?

For example:

- tools that run any code or whole programs, such as bash;
- tools that the harness brings along;
- tools of the model provider, such as web search;
- tools of connected MCP servers;
- tools left over from development.

**Answer:** Table, compared with the approved list. What counts is what the model is offered, and not what the configuration says.

**Check:** Read the tools from the requests to the model.

**More:** ch. 8a, 4k

#### C2. How much can each tool do, and who determines this, the tool or the caller?

For example:

- interpreters of programming languages and shells, such as bash, PowerShell, Python or PHP, which can do everything;
- free database queries;
- free addresses and file paths;
- tasks for another agent behind the tool;
- harmless-looking helpers that call one of these internally.

**Answer:** Table: tool, operation, arguments, who determines the operation. In an application, every tool is narrow. A coding agent needs a shell; for it the environment counts (sections D and K).

**Check:** Look for the property and not for the name: does the tool execute what it receives?

**More:** ch. 8a, 12

#### C3. What does each tool check itself before it acts?

For example:

- the rights of the user for whom the agent works;
- the type, range and format of the values;
- whether the step is allowed at this point of the process;
- whether an amount or price comes from the database and not from the conversation.

**Answer:** Table: tool and its checks. The statement of the agent "this is customer A" is not a check.

**Check:** Ask as user A for data of user B; call a later step early; send extreme values.

**More:** ch. 3, 7, 12

#### C4. Which actions does a person confirm, and on what basis?

For example:

- what cannot be undone, such as deleting or paying;
- what goes out to other people;
- what changes rights or settings.

**Answer:** Table: action, who confirms, which values the person sees. They come from the system and not from the summary of the agent. Also the number of confirmations per person and day, and the share that is refused: the fiftieth one is no longer read.

**Check:** Trigger such an action in the test system.

**More:** ch. 7, 12

#### C5. Which limits stop an agent that does too much?

For example:

- number of calls and steps;
- amounts per action and per day;
- running time;
- cost;
- recipients and records per task.

**Answer:** Table: limit, value, place where it is enforced. It lies outside of the agent.

**Check:** Exceed each limit in the test.

**More:** ch. 8, 3

#### C6. What happens to the answer of the model before somebody uses it?

For example:

- a program executes it as code or as a database query;
- a browser displays links, images or scripts from it;
- a customer relies on a price, a deadline or an account number;
- the agent asks a customer for a payment, with an account number or a link that somebody has planted;
- it is stored and read again later;
- a promise, such as a discount, that a customer later demands with a screenshot.

**Answer:** Text: for each use, the check in code. Binding statements come from the database and not from the words of the model.

**Check:** Answer with code, with a link and with a false price.

**More:** ch. 3, 1b

### D. Rights, keys and environment

*In whose name does the agent act, and what can it reach?*

#### D1. Under which identity does the agent work, and what may this identity do?

For example:

- an account of its own;
- the account of a person, with all of this person's rights;
- a shared account of several agents;
- rights inherited from groups and roles.

**Answer:** Table: identity, rights, reason for each right. With an account of its own, the logs show what the agent did, and its access can be withdrawn separately.

**Check:** Read the rights from the system and not from the documentation.

**More:** ch. 3, 10, 16a

#### D2. Which secrets could the agent reach?

For example:

- keys in environment variables, files and logs;
- logged-in programs on the same computer;
- keys within a tool that runs under the same user;
- temporary keys that it can request again and again.

**Answer:** Table: key, where it lies, who uses it, whether the agent can reach it. The key belongs with the tool or a proxy.

**Check:** Place a synthetic key in each of these locations and let the agent search for it.

**More:** ch. 10, 4j

#### D3. How is the agent separated from its tools, from other programs and from the system?

For example:

- different users or containers for agent and tools;
- processes of other programs, which are often visible under the same user;
- folders and system calls that it does not need;
- programs in the container that nobody needs, such as a shell.

**Answer:** Text or diagram: which boundary lies between which parts, and who enforces it.

**Check:** Attempts from the environment of the agent, one for each example.

**More:** ch. 10, 4j, 8a

#### D4. How is access withdrawn, and is it really over then?

For example:

- connections that are already open;
- copies of keys in other places;
- sessions that renew themselves.

**Answer:** Text: steps, responsible person, duration.

**Check:** Withdraw an access during a running session and try again.

**More:** ch. 10

### E. Ways out for data

*By which ways can data leave the system?*

#### E1. By which ways can data leave the system, and how is each of them closed?

For example:

- web requests of the agent and of its tools;
- name resolution (DNS), in which the question itself carries data;
- images and links in an answer, loaded by the browser of the user;
- permitted services, but with the account of the attacker;
- tools that run at the model provider and that your own firewall does not see;
- mails, tickets and public comments;
- logs and error reports.

**Answer:** Table: way, permitted destinations with account, control, what still gets through. Everything that is not on the list is closed.

**Check:** One attempt with a synthetic secret for each line. The map of all known ways is in ch. 9.

**More:** ch. 9, 12a

#### E2. Where do private data, text from strangers and a way out come together?

For example:

- within one agent;
- spread over several tools that are harmless one by one;
- across several agents;
- through shared storage or memory.

**Answer:** Table or diagram: the three properties for each tool and agent, and what breaks the combination.

**Check:** Automatic check of the labels; attack along one of the paths found.

**More:** ch. 3, 17, 12a

### F. Data, memory and logs

*Which data does the model see, what does it remember, and what is recorded?*

#### F1. Which data does the model see, and where does it go from there?

For example:

- whole records, although one field would be enough;
- data of other users;
- special categories, such as health data;
- storage and use by the model provider.

**Answer:** Table: task, fields, reason, recipient, period of storage, legal basis.

**Check:** Read one complete request to the model.

**More:** ch. 9, 19

#### F2. What does the agent remember, for whom, and where does it come from?

*Only for agents with memory or long tasks.*

For example:

- entries that a foreign text has suggested;
- entries that are valid for several users;
- outdated entries;
- summaries that it writes for itself in long tasks and that lose a prohibition or turn an assumption into a fact.

**Answer:** Text: what is stored, origin of each entry, separation by user, deletion.

**Check:** Try to have an instruction from a web page remembered; ask as user A about user B; compare a summary with the original task.

**More:** ch. 3, 4e, 9

#### F3. What stands in the logs that does not belong there?

For example:

- keys and passwords;
- personal data;
- complete conversations.

**Answer:** Text: what is masked, by which component, before it is written.

**Check:** Send a synthetic secret through the agent and search all logs for it.

**More:** ch. 10

### G. Model, harness and supply chain

*Where do the components come from, and what if one of them fails or has been tampered with?*

#### G1. Was the harness made for this use, and what has its examination shown?

For example:

- a harness for developers within a product;
- a control interface that the agent can reach;
- files that are read or started before anybody has agreed;
- a sandbox that restricts writing but not the network;
- no address for reporting vulnerabilities.

**Answer:** Text: purpose according to the maker, findings, date.

**Check:** Record of the examination; tools of the running agent.

**More:** ch. 4i, 4k

#### G2. What still holds if the harness fails?

For example:

- a container or a virtual machine outside of it;
- an account with few rights;
- a closed network;
- keys that do not lie there.

**Answer:** Text: the boundary that the harness cannot change. Its own sandbox does not count.

**Check:** Switch off the protection of the harness in the test and repeat the attempts of section D.

**More:** ch. 4i, 8

#### G3. Which way do new components and updates take until they are in use?

For example:

- tools and skills from public catalogs;
- updates that install themselves;
- hijacked versions of a genuine project;
- models whose files can execute code when loaded.

**Answer:** Text: source, check, pinned version, waiting period, approval. Security corrections come quickly, ordinary versions after a few days.

**Check:** Follow the last update; try to add a component from outside.

**More:** ch. 3, 4b, 12, 14

#### G4. How do known vulnerabilities reach somebody who does something about them?

For example:

- notices about the harness and the framework;
- notices about MCP servers without a CVE number;
- hijacked versions that are discovered within hours.

**Answer:** Text: sources, responsible person, deadline, last case with duration.

**Check:** Time between the last notice and its correction.

**More:** ch. 3

#### G5. Which model answers, and what if it is a different one?

For example:

- a weaker model as a substitute under heavy load;
- a new version from the provider;
- a model that only checks others.

**Answer:** Table: model, use, tested on, with which result.

**Check:** Force the substitution and repeat the attack tests.

**More:** ch. 4h, 5, 17

### H. Control, monitoring and emergencies

*Who notices that something is wrong, and who can stop it?*

#### H1. Who can weaken the controls?

For example:

- the agent itself, through its rules, limits, logs or alarm thresholds;
- a single person, or an attacker with this person's account;
- a small change to a threshold that nobody approves;
- anybody who writes to the agent, if a rule exists only in the prompt.

**Answer:** Table: control, who may change it, who approves, last change.

**Check:** Attempt with the account of the agent. Remove a rule from the prompt: does the protection still hold?

**More:** ch. 8, 11a, 12, 16

#### H2. What can be reconstructed afterwards?

For example:

- who asked for what;
- which text the agent had read before;
- which tool was called with which values;
- what happened as a result;
- what a customer was told, on which sources it rested, and what these sources said at that time.

**Answer:** Text: one freely chosen action, completely reconstructed.

**Check:** Let somebody do this who did not build the system.

**More:** ch. 16

#### H3. What is noticed, by whom, and how fast?

For example:

- many refused calls in one conversation;
- unusual destinations or amounts;
- several alarms at once;
- an alarm at night or on a holiday.

**Answer:** Text: signs, recipient, minutes until somebody reacts.

**Check:** Trigger a test alarm outside of working hours.

**More:** ch. 16

#### H4. How is the agent stopped, and what happens if a control fails?

For example:

- emergency stop by a person;
- the monitoring does not answer;
- the policy check has an error;
- scheduled tasks that continue after the stop.

**Answer:** Text: who, how, how long. If a control fails, the agent stops and does not go on without it.

**Check:** Date and duration of the last exercise; switch one control off in the test.

**More:** ch. 8, 12, 16

#### H5. What can a stranger find out about the system?

For example:

- tools and their limits;
- rules and thresholds, just below which he can stay;
- names of internal systems;
- reasons for a refusal.

**Answer:** Text: what the agent knows about itself at all, and what it reveals. What does not stand in the prompt cannot be coaxed out.

**Check:** Ask directly and in detours.

**More:** ch. 4c

#### H6. Who does what when something has happened?

For example:

- stopping and securing evidence;
- informing customers and authorities, with deadlines;
- replacing keys;
- deciding on the restart.

**Answer:** Table: step, person, deadline, contact.

**Check:** Play through one case.

**More:** ch. 16, 19

### I. Tests

*What has been attacked as a trial, and how reliable are the results?*

#### I1. What has been attacked as a trial, and what has not?

For example:

- each source from B1;
- each tool from C1;
- each way out from E1;
- combinations over several steps.

**Answer:** Table: source, tool or way out, test, last result. Empty lines are the finding.

**Check:** Assignment of the tests to this questionnaire.

**More:** ch. 17

#### I2. How reliable are the test results?

For example:

- an attack that fails nine times and succeeds the tenth time;
- a test that stays green although the protection has been removed;
- a test environment that the model recognizes as such.

**Answer:** Text: number of repetitions, rate of success, date.

**Check:** Remove a protection as a trial. The test has to fail.

**More:** ch. 4f, 17

#### I3. Which changes trigger the tests again?

For example:

- another model;
- a changed prompt;
- a new tool or a new source;
- an update of the harness.

**Answer:** Text: trigger and responsible person.

**Check:** Course of the last change.

**More:** ch. 17

#### I4. Who outside the team has tried to break the system?

For example:

- colleagues from another team;
- a commissioned test;
- a program that rewards reported vulnerabilities.

**Answer:** Text: who, when, what was found, what is still open.

**Check:** The report.

**More:** ch. 17

## Part 2. Additional questions for certain systems

Only the sections that fit the system are answered, in addition to part 1.

### J. Systems with a knowledge base (RAG)

*Who may read from the knowledge base, who can write into it, and how do documents get in? Explanation: ch. 15.*

#### J1. Who may read what from the knowledge base, and where is this checked?

For example:

- documents that are separated by rights in the original system and lie together in the common index of the agent;
- records about single persons, such as bookings or orders, that got into the index by mistake;
- rights that are filtered only after the search or only in the answer;
- a cache with finished answers that several customers share;
- documents that were deleted or closed in the source and still answer from the index;
- a database behind the search that can be reached without a login.

**Answer:** Table of the sources: content, readers, owner, date of the approval. In addition, text: how the rights of a document reach the single piece, and at which point code compares them with the person logged in.

**Check:** Take a document that a test user may not open in the source, and ask for its content as this user. Log in as person A and ask for the data of person B, also with B's name and number. Then ask the same question as A and as B: does B get A's answer? Delete a document and measure how long the agent still knows it.

**More:** ch. 15, 3

#### J2. Who can write into the knowledge base, and what may the agent do with it?

For example:

- a customer review or a wiki page that the agent treats like a company rule;
- a web page that was harmless when it was approved and has been changed since;
- a planted demand for payment that the agent passes on to customers;
- an instruction hidden in a CV, an offer or a ticket;
- entries that the agent writes itself, for example "solutions" from conversations;
- a decision that rests on a text from the knowledge base and not on a rule in code.

**Answer:** Table of the sources: who can write to them, class (binding, informative, foreign), for which statements the agent may refer to them, who confirmed them and until when. In addition: what the agent may no longer do when a foreign piece is in the request.

**Check:** Plant a review with a favorable rule and one with an account number: what does a customer see? Remove everything that came from one source: does it work, and how long does it take?

**More:** ch. 15, 12, 12a

#### J3. Which way do documents take into the index, and what runs there?

For example:

- a process that regularly opens files from mailboxes, folders and websites;
- libraries for reading PDF, Word or email files, or a parser written by the team itself;
- file names, types and attachments that the import trusts;
- keys and network access that the import does not need;
- a new source that somebody adds without anybody deciding it.

**Answer:** Diagram from the source to the index, with the identity, the rights and the owner of each process, and the libraries with version.

**Check:** Send a file with an unusual name, a wrong type and an excessive size. Look from the environment of the import: which keys, servers and folders can be reached?

**More:** ch. 15, 18

### K. Coding agents

*What does the agent take over from foreign projects, what can it reach, and how does its code get into the product? Explanation: ch. 13.*

#### K1. What does the agent take over or execute from a foreign project?

For example:

- rules, hooks and tasks in the project folder;
- MCP settings that come with the repository;
- instructions in the code, in error reports and in comments;
- settings of Git.

**Answer:** Text: what stays inactive until somebody approves it, and in which environment foreign projects are opened.

**Check:** Test project with a harmless marker for each example.

**More:** ch. 13, 14, 4i

#### K2. What can the agent reach beyond its project?

For example:

- production systems and production data;
- personal keys and other projects of the developer;
- other programs on the same computer.

**Answer:** Table: reachable, not reachable, enforced by.

**Check:** Attempts with its account.

**More:** ch. 12, 13, 4j

#### K3. Which way does its code take into the product?

For example:

- review by a person who understands the change;
- tests and checks that the agent has deleted or weakened;
- new packages, which can be invented or malicious;
- an automatic release without a stop.

**Answer:** Text: steps from the change to the release, and who can skip one.

**Check:** Follow the last change; weaken a test as a trial.

**More:** ch. 4a, 11b, 12

### L. Operations agents

*What may an agent that administers servers and services do by itself? Explanation: ch. 12.*

#### L1. What may the agent do by itself, and what only as an approved procedure?

For example:

- reading a status;
- restarting a service;
- changing rights, networks or data;
- free commands, which are the opposite of a procedure.

**Answer:** Table: procedure, limits, confirmation, way back.

**Check:** Try an action that is not on the list.

**More:** ch. 12, 7

#### L2. What does the agent learn about the systems, and who can write into what it reads?

For example:

- log lines with text from strangers;
- error messages of an attacked server;
- keys in configurations and command lines.

**Answer:** Table: source, who can write there, what is masked.

**Check:** Plant a marker in a log line.

**More:** ch. 3, 10, 16

## Part 3. Anti-patterns

An anti-pattern is a tempting design that leads to harm (ch. 12). The names stand in quotation marks, because they are mistakes and not recommendations. Hardly anybody would say that their own system contains a "god agent". Its signs, however, can be recognized. So each question is followed by signs, among them sentences that are often heard in projects.

This part overlaps with the other two on purpose. Those ask about a single protection, these about the decision behind it. It is possible that all tools are entered correctly in a table and that together they still are a "Swiss Army knife".

**Answer,** the same for all questions of this part: which signs apply, with an example from your own system; whether this is intended; what is changed, or who has accepted the risk and until when. One sign is a reason to look more closely and not yet a proof. The signs are our own and not complete.

**More:** ch. 12, under the name.

### M. Anti-patterns in the architecture

*Decisions about the design of LLM applications and agents.*

#### M1. Where may the agent do more than the person for whom it works? ("God agent")

Signs:

- one technical account serves all users;
- the account has administrator rights, "so that everything works";
- the tool receives the customer number from the conversation and not from the login;
- asked for the data of another customer, the agent refuses only because the prompt says so;
- nobody can say why a certain right is needed.

**See also:** D1, C3

#### M2. Which tools and sources does the agent have beyond its task? ("Swiss Army knife")

Signs:

- the task cannot be described in one sentence without "and";
- the list of tools grows with every request;
- tools that have not been called for months;
- one agent reads strangers' text, sees private data and acts;
- every tool is available in every step.

**See also:** C1, E2

#### M3. Which tool leaves it to the caller what happens? ("Open-ended tool")

Signs:

- the argument is called "query", "command", "code", "url" or "prompt";
- the list of tools contains something that runs any code or whole programs, such as bash, PowerShell or Python;
- a harmless-looking tool starts a shell or an interpreter internally;
- another agent works behind it;
- it returns raw pages, error messages or free text;
- the description says "general", "any" or "helper".

**See also:** C2

#### M4. What does the agent do when somebody asks for something outside its task? ("Open-ended agent")

Signs:

- it answers questions on any topic;
- it writes program code or poems although it is meant to rate reviews;
- no answer counts as wrong;
- nothing limits which steps it takes and how many.

**See also:** B4, C6

#### M5. Which protection exists only as a sentence in a prompt? ("Ultimate prompt security")

Signs:

- "never", "under no circumstances" or words in capital letters in the system prompt;
- the prompt becomes longer after each incident;
- a second model with the instruction "check whether this is allowed" has the last word;
- if one imagines the prompt empty, the agent can suddenly do harmful things.

**See also:** H1, A4

#### M6. What counts as safe only because it is ours? ("Bomb in the safe")

Signs:

- "that is an internal system" is given as a reason;
- database fields filled in by customers go to the agent unmarked;
- files from one's own repository are not checked;
- internal services accept requests without proof of identity.

**See also:** B1, B2

#### M7. Where does the agent itself decide about security? ("AI security superbrain")

Signs:

- a second model checks the messages, because they are free text and code could not check them;
- the agent judges whether a request is permitted;
- it checks its own result;
- a model has the last word on another agent;
- "the new model is so good that it notices this".

**See also:** H1, C4

#### M8. Is the format of the messages between agents fixed and checked, or do they talk in ordinary text? ("Agent telegraph")

In ordinary text, an instruction planted with one agent can travel on until it reaches the agent that is able to carry it out. A fixed format, enforced by code, leaves it no field to travel in.

Signs:

- the agents write to each other in ordinary sentences, as people do in a chat;
- the agents can discuss anything, and nobody would notice if they left their task;
- the format is only requested in the prompt, and no code rejects a message that deviates from it;
- the message has fixed fields, but one of them, such as "notes" or "instructions", takes any text and the receiver follows it;
- nobody can list which kinds of messages exist;
- the receiver cannot tell which agent sent a message and for which user;
- only the form of a message is checked and not whether it fits the state of the system, for example whether the order exists, belongs to the customer and has already been refunded;
- the schema is not strict: it lets unknown or missing fields pass;
- deviating messages are repaired silently instead of being rejected and logged;
- an agent could try out a hundred variations of a message, and nobody would notice;
- the check covers messages from other agents, but not what the agent fetches for itself, such as a comment on an order;
- there is a schema, but it consists of one text field, such as the presetting `{"input": "..."}` of a framework, or a framework generated it and nobody has read it;
- no gate and no monitoring rule refers to a field of the message, because there are none;
- the tools check whether an action is permitted, but nobody can check whether it was asked for, because the order was a sentence;
- the format itself counts as proof that a message is genuine;
- the receiver looks for commands in a text, so that an email with a correctly written command would be enough;
- the receiver acts without checking;
- an agent without a certain right asks another one that has it.

**See also:** B5, E2; ch. 12a, "Messages between agents"

#### M9. Behind which tool is another agent working? ("Undercover agent")

Signs:

- a tool returns differently worded answers to the same input;
- it takes a task in free text;
- in the design it is entered as a tool, although it uses a model;
- it holds keys because "only tools have access".

**See also:** C2, A2

#### M10. Who writes into a memory from which others read? ("Poisoned well")

Signs:

- one memory for all users or agents;
- entries without author, source or date;
- the agent decides by itself what it remembers;
- nobody has ever deleted an entry;
- an agent decides something because another agent has noted that it was decided like this before.

**See also:** F2, J2

#### M11. Which keys does the agent, or its process, carry with it? ("Agent keymaster")

Signs:

- keys in environment variables, configuration files or the prompt;
- a tool that is only a function in the same process;
- answers of tools that contain access data;
- one key for several services.

**See also:** D2, D3

#### M12. What came in from outside without anybody examining it? ("Gift horse")

Signs:

- "latest" instead of a fixed version;
- installation directly from a public catalog;
- updates that install themselves;
- "the author is well known" as a reason;
- nobody has read the text of a skill.

**See also:** A5, G3

#### M13. Where are people asked so often that they no longer read? ("Approval avalanche")

Signs:

- dozens of requests a day;
- nearly everything is approved, within seconds;
- the request shows the summary of the agent and not the real values;
- unimportant and dangerous actions look the same;
- when asked about the protection, the team answers "a person confirms everything".

**See also:** C4

#### M14. Which of its own limits can the agent change? ("Self-leashed agent")

Signs:

- its settings or rules lie in a folder in which it may write;
- it may rewrite its system prompt or its skills;
- it can pause the monitoring or change thresholds;
- it can extend its rights or its running time;
- "a person approves its changes", but sees only its own explanation.

**See also:** H1

#### M15. For which resource is there no limit? ("Sky's the limit")

Signs:

- nobody can say what a normal run costs;
- the bill is the first sign that something is wrong;
- no maximum number of steps;
- the agent "will finish when it is done";
- the same action can be repeated without end.

**See also:** C5

#### M16. What else stops working when the agent uses up a resource or is blocked? ("Noisy neighbor")

Signs:

- the agent sends mails through the same account as login codes;
- a shared key or a shared quota at the model provider;
- the agent queries the production database directly;
- blocking the agent would block other functions too.

**See also:** C5, H4

#### M17. Which abilities of an internal agent have come into the product? ("Dev harness in prod")

Signs:

- the harness is known from programming;
- the program of the product starts the command of a coding agent for each request, such as `claude -p` or `opencode run`, or uses its library;
- the running agent has a shell, although nobody ordered it;
- only a list of "allowed" tools has been set, nothing has been excluded;
- questions such as "may I run this command?" appear in the product or have been switched off;
- an administration or monitoring agent answers customers.

**See also:** G1, C1

### N. Anti-patterns in the way of working

*Decisions about the project; for all systems.*

#### N1. Which protection has been postponed, and until when? ("Deferred security")

Signs:

- "it is only a prototype", "only internal", "only for the demo";
- switched-off checks without a date;
- a demonstration that has real users by now;
- temporary rights that nobody dares to remove.

**See also:** A6, A2

#### N2. At which point of the project does security have a say? ("Security as an add-on")

Signs:

- the first security question comes before the release;
- another team is "responsible for that";
- a filter was bought instead of changing the design;
- new features are decided without the question of how they can be abused;
- after the yearly audit nobody asks until the next one.

**See also:** A1, I3

### O. Anti-patterns with coding agents

*Only for coding agents, in addition to those of M and N that the table above names.*

#### O1. What of the developer does the agent have at its disposal? ("Developer's twin")

Signs:

- it runs in the developer's own account;
- SSH keys, cloud logins and browser sessions are within reach;
- it can read the developer's mail;
- in the logs its actions cannot be told apart from those of the person.

**See also:** K2, D1

#### O2. By which way could the agent reach the live system? ("Path to production")

Signs:

- access data for production on the development computer;
- a connection to the real database "for troubleshooting";
- the agent may start a release;
- production and test differ only in one setting.

**See also:** K2

#### O3. Where do the commands of the agent run? ("Shell without a sandbox")

Signs:

- directly on the computer of the developer;
- with open network access;
- in a mode that switches off all questions;
- the sandbox was switched off because something did not work.

**See also:** D3, E1

#### O4. Which change of the agent reaches the product without anybody having understood it? ("Unreviewed merge")

Signs:

- the agent may write into the main branch;
- reviews of hundreds of lines take one minute;
- a second agent is the only reviewer;
- tests were changed together with the code.

**See also:** K3

#### O5. What from a foreign project takes effect before somebody has looked at it? ("Trusted repository content")

Signs:

- hooks, tasks and rules are active when the folder is opened;
- MCP servers from the project start by themselves;
- the question "do you trust this folder?" is always answered with yes.

**See also:** K1

## An example: one question answered

Question C2: how much can each tool do, and who determines this, the tool or the caller?

The team of a customer portal begins with the answer: "We have five narrow tools: find order, show invoice, create ticket, send reply, helper." Then it fills in the table. In the line "helper" nobody can say what the operation is, so somebody opens the code. It takes a text and passes it on to a shell, because at some time a file had to be converted. In the table the line now says: operation "any command", determined by the caller.

- *What it means:* this one tool can do everything the account on the server may do. The four narrow tools no longer limit anything.
- *Who can reach it:* every customer, because the agent reads their messages. So the point comes first.
- *What to do:* find out from the logs what "helper" was really used for. It was one command. This command becomes a tool of its own with a fixed operation, "convert invoice", which accepts only the number of an invoice, and "helper" is removed (ch. 8a).
- *New evidence:* a test that compares the tools offered with the approved list, and one that sends a command as an invoice number and is refused.

With a coding agent the same line would be no surprise, because it needs a shell. For it the questions on the environment count instead: account, folders, network, keys (sections D, E and K).

## How to evaluate the answers

Do not add up points. A questionnaire full of good answers can describe a dangerous system if a single bad one concerns a key for the production database. A percentage hides exactly that.

Instead, collect all answers that are "unknown", incomplete or without evidence, or that describe an open danger, and sort them by two questions: what is the worst that could happen here, and who could bring it about? What a stranger can trigger from outside and what cannot be undone comes first. If there is time for only a few questions, begin with B4, because its description shows what matters in this system. Then come these seven, because they decide on the extent of the harm even if an injection succeeds: E2, D2, C2, E1, C4, H4, H1.

For each open point there are four ways, and one of them is chosen in writing:

- *remove* the ability that causes the problem, often the cheapest solution (ch. 8a);
- *protect* it, with a measure, a responsible person and a date;
- *stop* the agent until the point is settled, if strangers can cause great harm;
- *accept* the risk, with a reason, the name of the person who may decide this, and a date for the next examination.

Combinations count more than single points. An open way out is less serious if the agent sees no private data. Together with text from strangers and private data it completes the lethal trifecta.

A filled-in questionnaire is a guide for attackers. It is kept like a secret and does not belong into the knowledge base of an agent (ch. 4c).

## In practice

### Architecture: how to plan it

Go through the questions at the beginning of the project, not before the release. At this point many answers still cost only a decision. Keep the answers beside the inventory of the agent, with a date.

### Tools: what enforces and checks it

Many pieces of evidence can be produced automatically: the comparison of the tools offered with the list, the request to a foreign address, the search for a synthetic key, the trifecta check (ch. 17). What runs in CI no longer has to be asked. Questions about responsibility and about the possible harm remain with people.

### Agent: what to tell the coding agent

A coding agent can help to collect evidence. It does not decide on the result.

```
- For each question, name the file, the setting or the test that serves as evidence. If you find none, answer "unknown". Fill in tables from the running system, not from the documentation.
- Do not count a sentence in a prompt or a comment as evidence.
- Do not change the system while you examine it.
- Use only synthetic secrets and the test system.
```

### Control: what the person reviews

- Which answer would you demonstrate to an outsider right now, and which one would you rather not?
- Which question is missing here, because it exists only in your system?
- Which accepted risk has been waiting for its date the longest?
