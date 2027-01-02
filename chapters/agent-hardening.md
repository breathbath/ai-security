---
title: "Agent hardening: removing what the task does not need"
chapter: "26"
part: "Part V. Secure architecture and principles"
---
# 26. Agent hardening: removing what the task does not need

Whoever puts a server into operation does not leave it as it was delivered. Services that nobody uses are switched off, standard passwords are changed, programs that are not needed are removed. This is called hardening. NIST describes it as a process that takes means of attack away, by closing vulnerabilities and turning off what is not essential ([NIST](https://csrc.nist.gov/glossary/term/hardening)). With containers the idea has been carried far: a hardened image contains the application and what it needs to run, but no command line, no package manager and no tools for looking around ([Docker](https://docs.docker.com/dhi/core-concepts/distroless/)). An attacker who gets in finds an empty room.

The same practice can be applied to agents. An agent has more places at which something superfluous collects than a server has: not only programs and services, but also tools, instructions, memory, connections and abilities of the model provider. A travel assistant that was once connected to the calendar of the whole company for a demonstration still has this connection a year later. Nobody uses it, and nobody has removed it.

## The problem: what is unused is not harmless

A function that nobody uses attracts no attention. It is not tested, not updated and not watched. For an attacker it is as good as any other. With agents there is a further point: the model is told about every tool that is offered to it, so a planted instruction can call one that no user has ever called.

NIST has a control for this in its catalog for information systems, called least functionality: a system offers only the abilities that its task requires, what is unnecessary is restricted or blocked, and the rest is reviewed at intervals. In stricter variants only approved programs may run at all ([NIST SP 800-53, CM-7](https://csf.tools/reference/nist-sp-800-53/r5/cm/cm-7/)). Hardening an agent means applying this control to everything that belongs to the agent.

## Where it stands among the other measures

Three terms are easily confused:

- **Architecture** (ch. 32) decides at the beginning which parts there are and who may do what. An agent that starts empty needs little hardening.
- **Hardening** takes away from a finished or ready-made system what the task does not need, and closes known weaknesses. It is necessary because hardly any agent is built from nothing: harness, framework, container and provider bring presettings along, and with time more is added.
- **Containment** (ch. 25) limits what remains: quotas, confirmations, an emergency stop.

So hardening is not a substitute for a good design. An agent with broad rights that is needed in this form by its design cannot be hardened into a safe one.

## What is hardened

| Layer | What is removed or closed | How to recognize that it worked | Details |
| --- | --- | --- | --- |
| Tools | Everything the task does not use, including tools that a harness brings along; above all tools with open logic, such as a command line | The list offered to the model equals the approved list | ch. 15, 20 |
| Arguments of tools | Free text, free addresses, free paths, where a fixed value is enough | A call with a foreign value is refused | ch. 20, "open-ended tool" |
| Rights and keys | Rights beyond the task, permanent keys, keys in the environment | A search in the agent's environment finds no key | ch. 28 |
| Harness | Automatic loading of settings, extensions and instruction files; modes without checks; open control interfaces | A planted settings file has no effect | ch. 14, 33 |
| Model provider | Tools on the provider's side that are not needed | A request with such a tool is refused | ch. 32 |
| Container and operating system | Command line, additional programs, writable folders, administrator rights, system calls that are not needed | A command cannot be started | ch. 10 |
| Network | All destinations except the listed ones, including name resolution | A request to a foreign address fails | ch. 27 |
| Memory and knowledge base | Old entries without a known origin, write access for strangers | Entries without an origin are not loaded | ch. 7, 27 |
| Prompt | Outdated rules, internal details such as names of systems and thresholds | The prompt could be published without harm | ch. 11, 30 |
| Versions | Known vulnerabilities in harness, framework and libraries | No open entry in the vulnerability scan | ch. 4 |

The table is a map and not a program that every agent has to go through in full. What comes first depends on what can cause the greatest harm.

## How to proceed

1. **Write down what the task needs.** This is the approved list: tools, destinations, data, rights. Without it nobody can say what is superfluous.
2. **Find out everything that is potentially there,** above all what nobody has switched on, because it is available by default:
   - *Tools:* the built-in ones of the harness, those of extensions and skills, those of the model provider. The running agent counts, not the configuration. The two can differ: in one widespread library a list of "allowed" tools determines only which ones run without a question, and the others remain available ([Anthropic](https://code.claude.com/docs/en/agent-sdk/permissions.md)).
   - *Servers:* connected MCP servers, also those that come from a project folder, a user account or the settings of the organization, and each single tool that they offer. The protocol has a request for this that returns the list of tools; the list can change while the server is running ([MCP specification](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)).
   - *Access:* keys in the environment, in files and in logged-in programs; rights of the account under which the agent runs, including those it inherits from groups and roles.
   - *Ways out:* which addresses can be reached, including name resolution and internal services (map: ch. 27).
   - *The environment:* programs in the container, readable and writable folders, neighboring processes (ch. 10).

   Three sources complement each other: the documentation of the presettings, the requests to the model in the log, which contain the tools offered (not only the first one, because some harnesses load tools later), and trying it out from the agent's environment. Asking the agent itself is a quick beginning, but no proof, because it can leave something out or invent something.
3. **Switch off everything that is not on the approved list.** Removing is better than forbidding, and forbidding in code or in the operating system is better than forbidding in the prompt. What does not exist cannot be reached by a detour.
4. **Test both directions.** The agent must still be able to do its work, and the forbidden attempts must fail.
5. **Record the result as a baseline and compare automatically.** Every update of the harness, the framework or the provider can bring new functions. Without a comparison the agent grows back.

Existing agents are best hardened in small steps, with a look at the logs: which tools were called in the last weeks, and by whom? What was never used is a candidate for removal, but not a certain one. A rarely needed tool, such as the one for the annual report, would appear unused as well. So the owner of the agent is asked before it is removed.

## Tools are weighed, not counted

A list with five tools looks short. If one of them is called "bash", it is not. Bash is the command line of many Linux systems, and as a tool it often appears in the list exactly under this name. For the model it is one tool with essentially one field, the command ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool)). What is written into this field can be anything, because a command line is not only an operating surface but a complete programming language ([GNU](https://www.gnu.org/software/bash/manual/html_node/What-is-a-shell_003f.html)). Through this one entry the agent can start every program on the computer that its account may start: read files, build connections, look at processes. If a program is missing, it writes one. So one line in the list can weigh more than all the others together.

Bash is only the best-known name. There are many such programs, called shells: sh, zsh and fish on Linux and macOS, PowerShell and the command prompt on Windows. In the list of tools the entry can also be called "terminal", "execute" or "run command". So do not search for the word "bash", but for the property: a tool that accepts a command as text and has it executed.

Such tools have open logic: the operation is not fixed by the tool but arrives with the call (ch. 20, "open-ended tool"). The command line is the clearest example, but not the only one:

- running code, for example in Python, PHP, JavaScript or another programming language. This opens the same doors as a shell: with a few lines, a program reads files, builds connections and starts other programs;
- any database query instead of a fixed one;
- a browser that the agent operates freely, or a request to any address;
- a tool behind which another agent works out for itself what to do;
- a harmless-looking helper that calls one of these internally, for example a converter that passes a file name on to the command line.

Therefore every tool on the list gets a second question. The first one is: is it needed? The second one is: does it itself determine what happens, or does the caller? This is how to deal with tools of the second kind:

1. **Agent in an application: remove it.** In its place comes a tool with a fixed operation. "Show the status of order N" instead of "run this query". Usually it turns out that the agent used the open tool for only three or four operations.
2. **Agent that needs it for its work, such as a coding agent: the list of tools no longer says anything about the limits.** What the account, the sandbox and the network permit now counts. This is where the hardening takes place (ch. 10 and 33).
3. **A list of permitted commands is not a boundary.** It helps against mistakes, but the text of a command can be written in many ways, and permitted programs can often start others. Whoever puts a language such as Python on the list of permitted commands has permitted everything. Anthropic calls such a check in its own documentation a tripwire and names isolation as the real control ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool)). A list of forbidden commands is weaker still, because it misses everything that nobody has thought of.

What about a language that is merely installed? Many agents are written in Python themselves, so it cannot simply be removed from the container. As long as no tool leads to it, the model does not reach it; the text of an attacker alone does not start a program. It becomes important when somebody takes over the application through a hole: then everything that lies in the container is a tool for the next step. So languages, shells and package managers that the application does not need are removed, and for the one that remains the restrictions of the operating system apply (ch. 10).

### "I need bash, because I have to run a command"

This is the most frequent reason for a command line in an application, and it does not hold. A single command needs a single tool, not a programming language. If an agent for a logistics company has to convert a delivery note into a PDF with a certain program, it does not get bash with the request to use only this program. It gets a tool "convert delivery note", which accepts the number of the delivery note. The command itself stands in the code of the tool, written by the team. The agent does not see it and cannot change it.

The wrapping has to be done properly, otherwise the open logic returns through the back door. OWASP describes the rules for this ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)):

- First ask whether a command is needed at all. For many tasks the programming language has a function of its own, for example for creating a folder.
- The program is fixed, and the arguments are handed over separately from it, not joined to one line of text that a shell interprets.
- Each argument is checked against permitted values or a narrow pattern. A number is only a number.
- A value must not be able to turn into an option of the program. Some programs start others or write files if they receive the right option, so a permitted program with free arguments is not a closed tool.

What the agent gets back is limited as well: a status and the result, not the complete output of the program with paths and error messages. The tool runs with its own narrow rights (ch. 28), because the program it calls can have holes too.

The effort is small, usually one function per command. If the list of commands to be wrapped becomes long and nobody can say in advance what will be needed, this is a sign that the task belongs to a coding or operations agent in a closed environment and not into the application.

## Two kinds of agents, two degrees

**An agent in an application** can be hardened far. Its task is known, so nearly every line of the table can be applied strictly, up to a container without a command line.

**A coding agent** needs a command line, files and usually a network. Here hardening means closing the environment around it: no personal keys, no foreign project folders, listed destinations, no automatic loading of files from foreign repositories (ch. 33). An agent for operations lies in between: its powers remain, but as approved procedures and not as a free command line (ch. 20).

## What hardening does not solve

- It does not prevent injections. The model can still be deceived. It then has less with which it could do harm.
- It does not protect against the misuse of what is needed. An agent that has to issue refunds can be persuaded to issue a wrong one. For this there are limits, checks in code and confirmation by a person (ch. 24 and 25).
- It ages. New vulnerabilities appear, and new functions are added.
- It costs something. Troubleshooting becomes harder when a container has no tools for looking around; Docker names this as a drawback of its own hardened images and offers a separate, temporary access for it ([Docker](https://docs.docker.com/dhi/core-concepts/distroless/)). With an agent, a development environment with more freedom and synthetic data helps, so that nobody loosens the production environment in a hurry.

## In practice

### Architecture: how to plan it

Begin empty and add, instead of beginning full and removing. The approved list belongs to the design and lies in the repository, with an owner. Development and production have separate configurations.

### Tools: what enforces and checks it

A test in CI that compares tools, destinations and rights of the running agent with the approved list. Minimal container images. Vulnerability scanners for libraries and images. The settings of the model provider for the whole organization, for example for switching off page fetching ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool)). None of these tools knows what the task needs; this list has to come from the team.

### Agent: what to tell the coding agent

```
- Do not add a tool, a destination, a right or a library without entering it in the approved list and naming the task that needs it.
- Remove what is no longer used in the same change. Do not leave it switched off.
- Exclude the built-in tools of a harness explicitly.
- Do not add a tool that executes what it receives (command line, code, free queries, free addresses). Propose a fixed operation. If this is not possible, stop and ask.
- Write a test for each removed ability that shows that it is no longer available.
- If something does not work after hardening, name what is missing. Do not loosen the baseline.
```

### Control: what the person reviews

- What can this agent do that it has not done in the last three months, and who still needs it?
- Which tools on the list execute what the caller sends them, and what limits them if not the list?
- Which entry of the approved list would you no longer approve today?
- When was the baseline last compared with the running agent?
