---
title: "The right harness in the wrong place"
chapter: "4k"
part: "Part II. Risks and vulnerabilities"
---
# 4k. The right harness in the wrong place

A team wants to add an assistant to its customer portal. It already knows an excellent agent: the one with which the developers write their code. The program around it, the harness, is available as a library. After two days the assistant answers questions about invoices. It could also read files on the server and run commands there. Nobody has decided that. The abilities came along.

The harness in this example has no hole, and its maker is honest. It was made for a different use: for a developer who sits in front of it, wants commands to be run and sees what happens. In the portal strangers sit in front of it. Chapter 4i asks whether a harness can be trusted. This chapter asks whether it was made for the place where it stands.

The rules here concern agents in applications. For a coding agent in its own place see ch. 13.

## The attacker's view

The attacker writes to the assistant like any other customer. He does not know which program is behind it, but he can guess: there are only a few widespread harnesses, their tools are documented, and an agent often tells what it can do (ch. 4c).

He then asks for something that this harness has always been able to do. He needs no vulnerability. For the harness, reading a file or running a command is not an attack but its purpose.

What has to come together: a harness with technical tools serves people who are strangers or reads their texts, the tools have not been taken away, and there is something worth reaching on the server.

## The risk

A harness for developers comes with tools for developers. Some makers offer it as a library for applications of one's own, with the same tools as the coding agent, among them reading and changing files and running commands ([Anthropic](https://code.claude.com/docs/en/agent-sdk/overview.md)). For applications that need this it saves much work. The danger lies in the presettings, which fit the original use:

- *The tools are there unless somebody removes them.* A list of "allowed" tools does not always mean that only these exist. In the library mentioned it determines which tools run without a question; the others remain available until they are excluded ([Anthropic](https://code.claude.com/docs/en/agent-sdk/permissions.md)). OpenCode, an open-source coding agent, permits every action in its basic setting unless a rule says otherwise ([OpenCode](https://opencode.ai/docs/permissions/)).
- *The protection expects a person who watches.* A question such as "may I run this command?" is meant for the developer. In a product nobody is there who could answer it sensibly. Either the customer is asked, that is, possibly the attacker, or the question is switched off so that the product runs.
- *Settings are loaded from the surroundings.* Instruction files, extensions and saved settings that are practical in a project folder reach the product unnoticed.

The shortest way into this situation is a single command. Coding agents can also be started without a conversation window, so that a script passes a task and receives the answer. Claude Code offers `claude -p` for this ([Anthropic](https://code.claude.com/docs/en/headless)), OpenCode `opencode run` ([OpenCode](https://opencode.ai/docs/cli/)). For scripts and automatic checks of the developers this is the intended use. If the program of a product calls the same command for every message from a customer, the whole coding agent stands behind the chat, although the code shows only one line. In the case of Claude Code, the documentation warns that this mode starts hooks and MCP servers configured in the project folder even if nobody has ever trusted this folder, unless the option `--bare` is set. That option does not make a product agent out of it: command line, reading and changing files are still among the tools ([Anthropic](https://code.claude.com/docs/en/headless)).

Such a call is easy to find: search the code of the product for the start of other programs and for the names of coding agents. What this search misses is a call hidden in a library or a separate service, therefore also look at the tools in the requests to the model and at the processes that the running product starts.

If running commands is among the tools, the list of the other tools hardly matters any more. A command can do everything the account on the server may do: open files, start programs, build connections, look at other processes (ch. 4j). All requests to the operating system that this account is permitted are then within reach of the chat.

The same applies to agents for other internal work. An agent for administration brings rights to change servers and accounts. An agent for monitoring brings a view of logs and of the structure of the system. It only reads, and yet it can tell a stranger how the system is protected.

Two thinking traps lead there: "it works so well for programming" and "the extra tools do no harm" (explained in ch. 12, "dev harness in prod"). The tests of the team confirm the first one, because they ask whether the assistant answers correctly, and not what else it could do.

The decision behind this risk is the anti-pattern "dev harness in prod" (ch. 12).

## What has happened

**A coding agent answered everybody who wrote.** The project Cline, itself a maker of a coding agent, used Claude Code from December 2025 to answer new error reports automatically. Everybody with a GitHub account could start it by opening a report, and it had the tools for commands, files and the web. A researcher showed on a copy of the project that the title of a report was enough to make the agent run foreign commands, and that the way could lead on to the keys for publishing. After he had made this public in February 2026, the project removed the automation within half an hour ([Snyk](https://snyk.io/blog/cline-supply-chain-attack-prompt-injection-github-actions/)).

It did not remain a demonstration only. An archive of GitHub shows that somebody else had already sent a report with such an instruction in January. Days after the publication a modified version of Cline was released with a stolen key. That the key was obtained in this way is not proven ([Michael Bargury](https://www.mbgsec.com/posts/2026-02-19-agent-repo-compromised-by-agent-to-install-an-agent/); ch. 3).

The task was to sort and answer reports. For this an agent needs to read the report, search the existing ones and set a label. It does not need a command line.

**Even the prepared protection had a gap.** The variant of Claude Code for GitHub removes keys before commands are run if strangers can start it. In a laboratory test the tool for reading files reached them all the same ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/); ch. 4i). The maker had thought of strangers, and it was still difficult to secure a harness of this kind afterwards for a place where they write.

## Recommended protection

| Step of the attacker | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| Finds out what the agent can do | Design: the technical tools do not exist | Questions about tools and system in the chat (ch. 4c) | Guessing from the behavior |
| Asks for a file or a command | Harness: all built-in tools excluded, single narrow tools added | Tools in the running agent that nobody has approved | Misuse of the narrow tools |
| Uses a tool that was overlooked | Operating system: no shell in the container, system calls and folders restricted (ch. 4j) | Started programs, access to files outside of the list | What the program itself needs |
| Takes data or keys along | No keys in the process, network closed (ch. 9, 10, 12a) | Unusual destinations | Permitted destinations that pass data on |

**Before the choice: is an agent needed?** If the steps are known in advance, code with single calls to a model is enough, and the question of the harness does not arise (first section of ch. 12a).

**First choice: a harness that begins empty.** Many applications need only a loop that calls the model and a handful of tools of their own. Such a harness has no command line that would have to be switched off. What is missing cannot be forgotten.

**Which framework?** A known and maintained one, and not one of one's own. Whoever writes a framework takes on work that others have already done, including the mistakes they have already found: the handling of tool calls, interruptions, errors and approvals. Its weaknesses are then known to nobody, and nobody reports them. A small loop around the model for a single task is something else; it consists of a few pages of code that one person can check completely. If it begins to grow and to serve several agents, it is on the way to becoming a framework, and this is the time to change to a ready-made one.

"Known" is a good beginning and not yet a proof. Langflow and LiteLLM were widely used when they were attacked in March 2026 (ch. 3). A well-known project is examined by more people, and it is also a more rewarding target. So the choice follows criteria that can be checked. The guide of the Open Source Security Foundation names among others whether the component is needed at all, whether it is the genuine one and not an imitation, how it is maintained and which security practices it follows ([OpenSSF](https://best.openssf.org/Concise-Guide-for-Evaluating-Open-Source-Software.html)). For a framework for agents we add:

- Does it begin without tools, and does it show what is sent to the model?
- Is there an address for reporting vulnerabilities, are they announced, and how fast did corrections come in the past?
- Do several people maintain it, or would it stand still if one of them left?
- How many other packages does it bring along? Each of them can be attacked too.

**Updates belong to it from the first day.** They close known vulnerabilities, and so they remove the largest part of this risk, but not all of it: a new hole exists before its correction, and an update can itself be manipulated. Therefore security updates come quickly and ordinary ones after a short waiting period, both with a test and from a checked source (ch. 12, "gift horse"). After each update the tools offered are compared with the approved list (ch. 8a).

**Second choice: strip the existing harness.** If a developer harness is used because of its other strengths, all built-in tools are excluded, and not only left off the list of permitted ones. Loading settings, extensions and instruction files from the surroundings is switched off. After that the test counts and not the configuration: look up in the log of the requests to the model which tools are really offered (procedure: ch. 8a). This list is compared in CI with the approved one, because an update of the harness can bring new tools.

Stripping alone is not enough. It depends on the harness observing its own settings, and holes occur there (ch. 4i). So the restriction at the level of the operating system comes on top.

**If the product has to run code,** for example to evaluate a customer's table, this happens in a separate disposable environment for each customer, without keys and without a network. OpenCode itself recommends a container or a virtual machine to anybody who needs real isolation ([OpenCode](https://github.com/anomalyco/opencode/security)).

The price: an application with an empty framework means more work in the beginning, because the tools have to be written, and conveniences of the ready-made coding harness are lost. A stripped harness has to be checked again after every update. For an internal prototype without strangers, without real data and without keys the ready-made harness is acceptable; the change belongs before the first outside user, not after.

## In practice

### Architecture: how to plan it

Write down the tools the task needs before choosing the harness. Choose the harness that brings the fewest others. An agent for internal technical work stays inside; the product receives a narrow tool that returns the one piece of information it needs.

### Tools: what enforces and checks it

A comparison of the tools actually offered with the approved list, as a test in CI. A container without a shell and without system tools. Restriction of system calls and folders by the operating system (examples: ch. 4j).

### Agent: what to tell the coding agent

```
- Do not build a coding, administration or monitoring agent into a product. Name the tools the task needs and propose a harness without others.
- If a harness with built-in tools is used, exclude all of them explicitly. Do not rely on a list of permitted tools.
- Switch off the loading of settings, extensions and instruction files from the surroundings.
- Write a test that reads the tools offered to the model and fails when one is not on the approved list.
```

### Control: what the person reviews

- For whom was this harness made, and who writes to it here?
- Which tools does the running agent really have, and who has looked?
- Who answers the approval questions of the harness in the product?
