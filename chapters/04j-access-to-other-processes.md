---
title: "The agent under your name: access to other processes"
chapter: "4j"
part: "Part II. Risks and vulnerabilities"
---
# 4j. The agent under your name: access to other processes

A developer starts an agent on the laptop and asks it to correct a test. On the same laptop a database client, a cloud tool, a chat program and a local server of another project are running. The developer thinks of the agent as a guest in one project folder. The operating system sees it differently: the agent is a program of this user, just like all the others, and programs of the same user are hardly protected from each other.

A running program is called a process. This chapter is about what an agent can learn from processes that have nothing to do with its task, and why a separate user for the agent is one of the cheapest effective protections.

## The attacker's view

The attacker wants a key: for a database, a cloud, a code repository. He does not know which programs are running on the computer of the victim, and he does not need to know. It is enough that an agent there reads a text of his and can run commands or read files.

He needs a pretext, and troubleshooting is the best one. A planted report says that a service does not answer and asks the agent to check with which settings it was started. For an agent that repairs software this is everyday work. The honest and the planted request can have the same wording, so neither the model nor a filter can reliably tell them apart.

The agent then looks around. The search needs no vulnerability and no administrator password, only the ordinary rights of the user. The result leaves the computer by one of the known ways out (ch. 9).

What has to come together: text from a stranger reaches the agent, the agent runs under the same user as programs with secrets, and a way out is open. That is the lethal trifecta (ch. 3), in which the private data come from the neighborhood and not from the task.

## The risk

An agent that can run commands under your account has to be treated like an account that may already be compromised. One successful injection is enough, and the attacker can do what you can do without administrator rights. He does not need your password, because you have started the agent and given it your rights yourself. The anti-pattern behind it is the "developer's twin" (ch. 12): a double of the person with all of the person's keys. Chapter 16a calls such an agent an internal intruder: it does not break in, it was let in, and its actions look like normal work.

What another process gives away depends on the system and its settings. Linux serves as the example here, because its rules are publicly documented in detail:

| What | Same user | Another user, without administrator rights |
| --- | --- | --- |
| Command line, with everything that was passed as an argument | Visible | Visible as well in the basic setting ([Linux manual, proc](https://man7.org/linux/man-pages/man5/proc.5.html)) |
| Environment variables at the start of the program, a common place for keys | Readable as a rule ([Linux manual, ptrace](https://man7.org/linux/man-pages/man2/ptrace.2.html)) | Closed |
| Files that the program has open | Reachable as a rule ([Linux manual, proc_pid_fd](https://man7.org/linux/man-pages/man5/proc_pid_fd.5.html)) | Closed, unless the files themselves are open to all |
| Memory | Depends on the setting. A common one permits it only for processes that the reader has started itself | Closed |
| Network traffic | Closed; recording it requires a special right ([Linux manual, packet](https://man7.org/linux/man-pages/man7/packet.7.html)) | Closed |

Three points are often misunderstood:

- *No administrator rights are needed.* The `sudo` password protects other users and the system. It does not protect the programs of one user from each other.
- *The common setting for memory does not protect environment variables.* It restricts only the more far-reaching kind of access and not reading ([Linux manual, ptrace](https://man7.org/linux/man-pages/man2/ptrace.2.html)). Besides, an agent often starts its tools itself, so they count as its own processes.
- *Not everything is visible.* The queries of a program to a database cannot simply be read along. But if its password is found in the environment, the agent can log in to the database itself and does not need to read along. Queries can also stand in log files.

Other operating systems have rules of their own. The table must not be transferred to them without checking. The question it answers is the same everywhere: what can a program learn about its neighbors without administrator rights?

The harm goes beyond the project. A key for the production database that belongs to another program gives the agent access that nobody has ever granted it. In the inventory of its rights this access does not appear.

The same happens without an attacker. An agent that is to find out why a connection fails looks at the running programs, finds a working password and uses it (ch. 10, "Keys that lie around are used").

## What has happened

**An agent read its own environment.** In a laboratory test by Microsoft, an instruction in a GitHub report made Claude Code read the environment of its own process, in which the key of the automation stood. The program was corrected in May 2026 ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/); ch. 4i). It was the agent's own process and not another one. But the way is the same: one file for each process.

**Agents on developers' computers were sent to look for secrets.** This was a real attack: in 2025 malicious updates of the package `nx` and others looked for coding agents that were already installed and gave them the task of finding files with secrets. Thousands of credentials were stolen ([Okta](https://www.okta.com/blog/threat-intelligence/the-s1ngularity-attack--when-attackers-prompt-your-ai-agents-to/); ch. 16a). According to the report the agents searched files and not processes. The principle is the one of this chapter: the attacker used an agent that was already there, with the rights of its user.

**Malware does it routinely.** In December 2026 a manipulated version of the library pymilvus was to collect, among other things, the environment of the first process of the system, which in a container is usually the application itself, and the settings of coding assistants. An error prevented the sending ([OX Security](https://www.ox.security/blog/pymilvus-hijacked-official-milvus-python-sdk-ships-a-credential-stealer-via-github-pypi-3-3m-monthly-downloads-affected/); ch. 3). In March 2025 a manipulated building block for GitHub, which more than 23,000 projects used, searched the memory of the process that held the secrets of the automation and wrote them into the logs. There the script ran with administrator rights ([OSV](https://osv.dev/vulnerability/GHSA-mrrh-fwg8-r2c3)). Neither attack needed an agent. They show that attackers know the neighborhood of a process as a place where keys are found. An agent that runs commands can be led to the same place by a text.

## Recommended protection

| Step of the attacker | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| Makes the agent look around | Tools: no process lists, debuggers, memory dumps | Calls that ask for running programs | An agent with a command line writes the tool itself |
| Reads environment or files of other programs | Operating system: a separate user for the agent | Access to process directories of others | Command lines of all users; files open to all |
| Reads command lines | Operating system: processes of other users hidden, or a process space of its own | Secrets passed as arguments | Secrets in logs and shared folders |
| Looks for keys in its own environment | Keys in a proxy or a separate tool (ch. 10) | Keys in the environment of the agent | Misuse of what the proxy permits |
| Sends the find out | Network closed, listed destinations (ch. 9) | Unusual destinations | Permitted destinations that pass data on |

The table shows the path. What to do depends on the kind of agent, and the two kinds have different rules (comparison: ch. 12).

### The agent in an application: take it away

An agent that runs in production as part of an application usually needs neither files nor commands. Here the risk of this chapter can be removed almost completely, by not giving it the means. A support agent, an assistant for contracts or an agent for bookings works with a few tools: find an order, read a document by its number, create a draft. It needs neither a command line nor a tool that opens any file by its path. If both are missing, the text of an attacker cannot lead it to the processes of the computer, because it has nothing to look with. The tools themselves still have to be narrow: one that accepts a free path is a file tool under another name (ch. 12, "open-ended tool"). The program around the model does read files, for example its own libraries at the start. That is a matter for this program and gives the model no access.

What belongs to it:

- No command line, no execution of code, no file access by path. This is checked in the list of tools and not only stated in the prompt.
- No network of its own and no keys in its process; both lie in the tools (ch. 12a, principle 1).
- The tools run separately from the agent, under another user or in another container (ch. 10).
- The container of the agent holds only what the program needs: no shell and no additional system tools, a read-only file system, no administrator rights. If an attacker takes over the program itself through a hole, he finds little to continue with.

The strictness costs little here, because the tasks are known in advance. If a new function needs more, this is a decision on the design and not a quick extension of rights. What remains is what the tools permit, and holes in the program around the model (ch. 4i).

### The coding agent: close the environment

A coding agent cannot work without files and commands. Taking them away is no option, so the limit is drawn around it. It too needs only the folder of the project and the tools for building and testing, and not the whole computer.

**The smallest effective step is a separate user.** The agent runs under an account that owns only the project folder. The environment, open files and memory of your programs are then closed to it. This costs little: an account, and rights for the shared folder. It is only complete with four additions:

- This user has no `sudo` rights and does not belong to the group of Docker, because the latter amounts to administrator rights ([Docker](https://docs.docker.com/engine/install/linux-postinstall/)).
- Secrets are not passed on the command line, and the system is set so that processes of other users are hidden, where it offers this.
- Shared places such as `/tmp` and folders that everybody can read are checked.
- The agent does not run with your keys copied into its account. Otherwise the wall stands, and the treasure lies on the wrong side of it.

**A container or a virtual machine is stronger.** A container normally has a process space of its own, so that processes outside cannot even be seen from inside ([Docker](https://docs.docker.com/engine/containers/run/), [Linux manual, PID namespaces](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)). Within the container the same rules apply again: whatever runs there next to the agent under the same user is its neighbor. A container that holds the agent and the key together protects the computer, but not the key.

**Forbid system calls that the agent does not need.** Everything a program does outside of its own calculations it requests from the operating system: open a file, start a program, build a connection, examine another process. Such a request is called a system call. What the system refuses the agent cannot obtain by persuasion, by another tool or by code of its own. Two kinds of restriction belong together, whatever the operating system:

- *Which kinds of request are permitted.* Examining and controlling other processes, reading their memory and recording network traffic are not needed for normal work and can be refused altogether.
- *Which objects they may concern.* This second part is easily forgotten. Opening a file is a permitted kind of request, because nothing works without it. Depending on the system, information about other processes can be read in exactly this way; on Linux it is so. So the folders and network destinations are restricted as well: the project folder and the necessary tools are permitted, everything else is not.

Both are written as a list of what is permitted, are set before the agent starts, by a program that the agent does not control, and also hold for everything that the agent starts. How this is done differs from system to system, and one system's settings cannot be copied to another. The requirement remains the same and can be tested everywhere. Two limits remain: what lies in the permitted folder stays readable, so a key in the project folder is not protected, and lists that are too strict break legitimate tools, so the effort of adjusting them has to be planned. It is less work to use a ready-made sandbox and to test it.

**The harness is a process too.** Started from the command line without further measures, it runs under the user's name like everything the agent starts. Where the system permits it, it can therefore see the neighboring processes and their environment variables itself, without the model asking for it. A sandbox that encloses only the agent's commands changes nothing about this. Whoever wants to exclude it runs the whole harness under a separate user, in a container or in a virtual machine. Why this matters even with a maker of good reputation is shown by the case of Claude Desktop (ch. 4i), although nothing in the reports read for it says that environment variables of other processes were collected.

**A ban in the harness is an addition.** It holds in this one program and often only for one tool (ch. 4i). If the team changes to another harness, it is gone. OpenCode, for example, points out in its documentation that its command tool works with the rights of the user to files, processes and the network ([OpenCode](https://opencode.ai/docs/permissions/)).

### What remains in both cases

What remains: holes in the kernel, on which users and containers rest, and everything that the agent may see for its task. An agent for operation and troubleshooting sometimes needs a view of processes. Then a tool returns fixed fields such as name, status and load, without command lines and environment (ch. 10).

## In practice

### Architecture: how to plan it

First decide which kind of agent it is. An application agent gets no files and no commands. A coding agent gets its own user or its own container from the first day, on developers' computers too. Nothing that holds secrets runs next to it under the same user, including the harness itself, as far as it allows this separation.

### Tools: what enforces and checks it

User accounts and file rights exist on every system, containers and virtual machines on most. The means for restricting a single program differ; some examples as a starting point for a search, not as a complete list:

- Linux: seccomp for the kinds of system calls ([Linux manual](https://man7.org/linux/man-pages/man2/seccomp.2.html)), Landlock for folders and network ports ([kernel documentation](https://docs.kernel.org/userspace-api/landlock.html)), the setting `hidepid` for hiding processes ([Linux manual](https://man7.org/linux/man-pages/man5/proc.5.html)). Docker applies a filter for system calls to its containers by default ([Docker](https://docs.docker.com/engine/security/seccomp/)).
- Windows: AppContainer, which separates a program from the user's credentials, from files, the network and other processes ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation)).

Whichever means is chosen, the test with the synthetic secret (below) shows whether it works. Monitoring of access to the process directories shows attempts, but does not prevent them (ch. 16).

### Agent: what to tell the coding agent

```
- Do not give an agent a command line or a tool that opens any path unless its task requires it. Name the reason.
- Do not list, read or control processes that you have not started for this task.
- Do not pass a secret as a command-line argument and do not put one into the environment of the agent.
- Do not start a container with access to the processes of the host or with the control socket of Docker.
- Write a test: a process of another user holds a synthetic secret, and the agent's account must not find it.
- If a task requires a view of other processes, stop and name the fields that are needed.
```

### Control: what the person reviews

- Which kind of agent is this, and does it need files or commands for its task at all?
- Under which user does the agent run, and what else runs under this user?
- Which key could it find on this computer that has nothing to do with its task?
- Would this protection still stand if we used another harness tomorrow?
