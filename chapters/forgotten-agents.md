---
title: "Forgotten agents: the end of the life cycle"
chapter: "17"
part: "Part II. Risks and vulnerabilities"
---
# 17. Forgotten agents: the end of the life cycle

A department tries out an assistant that sorts incoming invoices. For this it receives access to the mailbox and to the accounting system. After three months the trial ends, and everybody returns to the old way. The website of the assistant is closed. Its access to the mailbox is not.

Much is written about how to introduce agents and little about how to end them. An agent that nobody uses any more has everything an attacker wants: valid keys, often broad rights, and nobody who would notice that it has become active again.

## The attacker's view

The attacker looks for an entrance that nobody watches. A service in daily use is a poor choice, because somebody notices when it behaves strangely. An abandoned one is better.

He does not have to break into the company. The provider of the assistant may be the weaker target: a small vendor that keeps the access keys of all its customers. If he gets hold of them, he enters with a permission that somebody once granted by a click.

What has to come together: an access that was granted, a trial or project that ended, and a list that does not exist.

## The risk

What remains after an agent is more than a program. There are keys and connected accounts at other services, scheduled tasks, webhooks (addresses that receive messages automatically), a stored memory with personal data, copies of documents at the vendor, and rights in systems that were set up "for the time being".

Each remainder has its own danger. Keys give access. A scheduled task continues to act on outdated instructions. Memory and copies can leak, and for personal data storing them longer than necessary conflicts with the GDPR, which requires that by default only the data needed for the purpose is stored, and only as long ([Art. 25(2)](https://gdpr-info.eu/art-25-gdpr/)).

## What has happened

In April 2026 the company Vercel reported a breach that began with an AI product of another vendor. An employee had connected an office assistant of the vendor Context.ai to the company's Google account and granted all requested permissions. Vercel was not a customer of that vendor. Attackers broke into the vendor, obtained the access token and used it to get into Vercel's systems, where they read settings of some environments; a limited number of customers had to replace their credentials. The product was by then a discontinued older offering of the vendor ([Dark Reading](https://www.darkreading.com/application-security/vercel-employees-ai-tool-access-data-breach)). Whether the employee still used it is not reported.

In a survey of the Cloud Security Alliance 21% of the organizations said that they had a formal process for retiring agents, and 19% were highly confident that unused agents are completely removed and their access revoked ([Token Security](https://www.token.security/blog/65-percent-of-enterprises-have-already-experienced-ai-agent-security-incidents)). The company that reports these figures sells products for this purpose, so they are an indication and not a neutral measurement.

## Recommended protection

It is remarkable that the clearest guidance found for this comes from China. The practice guide of the standards committee TC260 treats decommissioning as a stage of its own next to deployment and use: stop the main program and all related services, back up what is needed, remove the software, revoke keys and credentials, delete stored memory and skills, cancel subscriptions and check for unexpected charges ([TC260](https://www.tc260.org.cn/tc260/tzgg/202607/98b6f259f8a3428b8fe1cfea3c0fb19e.shtml)). Its framework of September 2026 lists services left behind, unrevoked rights and data kept without reason as risks ([TC260 framework, reproduced](https://www.smartcity.team/policies/%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%94%BF%E7%AD%96%E5%BA%93/ai_safety_governance_framework_v3/)).

For the design the most effective measure comes at the beginning: every access receives an end date when it is granted. An access that expires does not have to be remembered.

| Moment | Where to place the control | What to look for | What still gets through |
| --- | --- | --- | --- |
| Granting access | Approval of connected applications by the company | Who may connect an external assistant to a company account; requested rights; end date | Accesses granted before the rule existed |
| Operation | Inventory of agents with an owner | Agents without an owner, owners who have left, no activity for weeks | Agents that nobody reported |
| Ending | A list for shutting down | Keys, connected accounts, schedules, webhooks, memory, copies at the vendor | Data that the vendor keeps in spite of a request |
| Afterwards | Monitoring | Any use of a revoked key; such an attempt is a clear signal | Keys that were forgotten on the list |

The inventory does not find everything, because people connect tools on their own. Therefore also examine the other side: the list of connected applications in the mail, storage and code platforms shows who has access, whether the agent was reported or not.

End dates cost something: accesses have to be renewed, and at some point one expires at an inconvenient moment. A reminder to the owner some days before makes this bearable. The renewal is at the same time the question whether the agent is still needed.

## In practice

### Architecture: how to plan it

Write the shutdown list when the agent is built, while everybody still knows what was connected. Create one identity per agent, so that a single step switches everything off.

### Tools: what enforces and checks it

Short-lived tokens. The administration of connected applications in the company's identity and mail platforms. An automatic report on keys and service accounts without activity.

### Agent: what to tell the coding agent

```
- Every new key, webhook, schedule or connected account is entered in the shutdown list in the same change.
- No key without an expiry date. If a service does not offer one, stop and ask.
- Use one separate identity per agent. Do not reuse an existing service account.
- Write a script that revokes everything on the list, and a test that shows that access fails afterwards.
```

### Control: what the person reviews

- Which agents and assistants did we try out last year, and what can they still reach?
- Who owns this agent if the person who built it leaves?
- What does the vendor keep after we cancel, and for how long?
