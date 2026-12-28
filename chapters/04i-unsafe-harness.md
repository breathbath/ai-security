---
title: "The unsafe harness: holes in the program around the model"
chapter: "4i"
part: "Part II. Threats"
---
# 4i. The unsafe harness: holes in the program around the model

A team compares language models for weeks: which one is smarter, which one resists planted instructions better? Then somebody installs a program that connects the chosen model with the files, the command line and the internet. Nobody examines this program. Yet it decides what the model may do.

Such a program is called a harness. It passes the model's wishes on to tools, asks the user for approval, runs commands in a sandbox and keeps the settings. Assistants for programming are the best-known example, but every agent has a harness, including the one a team writes itself. It is ordinary software with ordinary mistakes. If its protection has a hole, even the most careful model does not help.

## The attacker's view

The attacker does not have to persuade the model of anything dangerous. He looks for the place at which the harness decides about trust and gives it the right answer: a header that says "I am local", a command written in a way the check does not know, a settings file in a folder that the program reads before it asks.

He can see much of this in advance, because many harnesses are open source or can be downloaded and tried out. One hole works against all who use the same version.

What has to come together: a harness with a vulnerability, a way for the attacker's text or file to reach it, and something worth reaching on the same computer.

## The risk

The harness runs with the rights of the person who started it. A hole in it therefore gives away what this person can reach: files, keys, logged-in accounts. Approvals and the sandbox still appear on the screen, but they no longer hold.

This differs from prompt injection, although the two are often combined. An injection deceives the model. Here the program itself makes the mistake, and it can be corrected like other software. That is the good news of this chapter: a hole in a harness can be closed by an update, prompt injection cannot.

It also differs from a malicious component. In this chapter the makers are honest and the program is genuine. A harness can also be harmful on purpose, because somebody built it that way or took over its releases. Then no correction is to be expected from the maker, and the protection of the supply chain applies: a checked copy, a waiting period for updates and an internal registry (ch. 3, risk 5). The outer boundary described below helps in both cases.

## What has happened

The cases come from researchers. In the reports no attack on real users is mentioned.

**The agent could switch off its own sandbox.** DeepSeek Harness, an open-source program for coding agents, was controlled through an interface on the local computer. It accepted a request if the request itself claimed to be local. The sandbox restricted the writing of files, but not connections to the own computer. So a command run by the agent could reach the control interface, give its session full access and switch off the questions to the user. This worked with the default settings. A planted text that induces the agent to run the command would be enough; the researchers state this as the condition and did not demonstrate that step. The hole was closed within three days ([OX Security](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/)). It is a "self-leashed agent" (ch. 12) that nobody had planned: the leash was within reach.

DeepSeek itself had described the program as experimental, not audited and not suitable for production ([DeepSeek](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)). The warning was honest, but it helps only those who read it.

**Opening a folder was enough.** Another group examined programs of many makers and found the same mistake in Claude Code, Codex, Cursor, Goose, Qwen Code, Grok Build and Hermes. They call Git in the background to get to know a project, and Git can start a program named in the settings of the project. In some of them this happened before the user was asked whether the folder is trusted. The folder has to be handed over as files, for example as an archive; cloning from a server is not enough. At the time of publication several had been corrected and others not ([Manifold Security](https://www.manifold.security/blog/ai-coding-agents-git-hijack)).

**Commands without a question.** In Mistral Vibe six vulnerabilities allowed specially written commands to run without the expected approval ([Mistral](https://docs.mistral.ai/resources/release-notes/mai-2026-003-mistral-vibe-shell-permission-vulnerabilities); ch. 13).

Seen together, these cases do not say that the harness of one company or country is bad. The same kind of mistake occurs with large and small makers. They say that the harness has to be examined, whoever made it.

## Recommended protection

The harness goes through the same security control as any other software with far-reaching rights, before it is used and after every larger update. The following questions are our own, derived from the cases above.

| What to examine | Question | Reason |
| --- | --- | --- |
| The maker's statement | What does the maker say about audits, maturity and limits? Is there an address for reporting vulnerabilities? | A warning such as "not for production" is a result, not small print |
| Control interface | Can anything the agent starts reach the interface that changes permissions? Does it require a secret that the agent does not have? | DeepSeek Harness |
| Sandbox | What does it restrict: writing, reading, network, connections to the own computer? | A sandbox for files alone leaves the other ways open |
| Approvals | Is the text of a command checked, or does the system limit what a command can do? | Mistral Vibe |
| Start | What does the program read or run before the user has said yes to a folder? | The Git case |
| Updates | How fast do corrections come, and are vulnerabilities announced? | Whoever is not told does not update |

The examination has a limit: it finds known patterns and not every hole. Therefore a second boundary stands outside of the harness, one that it cannot change: a container, a virtual machine or a separate user account, without personal keys and with a restricted network (ch. 8 and 13). DeepSeek recommends a disposable environment for its own program ([DeepSeek](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md)). This boundary is also what remains between the discovery of a hole and the update.

Isolation in turn does not protect what lies inside: the project itself can still be changed or, where the network allows it, be copied. Review of the changes and a list of permitted addresses remain necessary.

What it costs: examining each new assistant delays its use, and the field produces new ones every week. A short list of approved harnesses with fixed versions makes this bearable. Whoever wants to try something new does it in the disposable environment, where no approval is needed because nothing valuable is in reach.

## In practice

### Architecture: how to plan it

Treat the harness as something that can fail. Put the outer boundary where the harness has no access to it. Keep the interface that changes permissions out of the reach of everything the agent starts.

### Tools: what enforces and checks it

A register of approved harnesses with versions, in the same place as skills and MCP servers (ch. 3). Containers or virtual machines as the outer boundary. Subscriptions to the security notices of each harness; not every maker publishes one, so also watch the public databases of vulnerabilities.

### Agent: what to tell the coding agent

Rules for a team that builds its own harness:

```
- The control interface requires a secret that is not available inside the sandbox. An address or a header stated by the caller is no proof of origin.
- The sandbox also blocks connections to the own computer, except for listed ports.
- Read and run nothing from a project folder before the user has approved it. This includes programs that are called in the background, such as Git.
- Write a test in which a process inside the sandbox tries to change its own permissions. It must fail.
```

### Control: what the person reviews

- Which harnesses are in use here, in which version, and who approved them?
- If this harness had a hole tomorrow, what could be reached from the computer it runs on?
- Does our sandbox stand outside of the harness, or is it a part of it?
