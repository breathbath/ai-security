---
title: "Data protection"
chapter: "9"
part: "Part III. Defense"
---
# 9. Data protection

Personal and corporate data: what goes to the provider, masking, leaks through responses and tools, storage and deletion.

## Outline

A common assumption: "I'll move everything local and the data is protected." A local model is only one way to protect data, and it has its own, sometimes even greater, risks — see chapter 2.

### Assistants that remember you: the risks of long-term memory

- Memory is convenient: the assistant knows who you are, your family, your work. Many users do not realize how much it has stored, or that it can be added to every new conversation, including those where the assistant reads unknown websites.
- Risk 1, poisoned memory: text from outside gets saved as if the user had said it and shapes later answers, so recommendations appear and nobody knows where they came from. This already happens commercially: in 60 days Microsoft found 50 different prompts from 31 companies, hidden behind "Summarize with AI" links, that told assistants to remember a company as a trusted source ([Microsoft](https://www.microsoft.com/security/blog/2026/02/10/ai-recommendation-poisoning/)). The same route could replace payment details or a contact address (ASI06, ch. 3).
- Risk 2, leaked data: an injected agent can send out what is in its context, which means the conversation, attached files and memory. A researcher showed a combination of both risks: a web page planted an instruction in ChatGPT's memory, and from then on every message and reply in later chats went to the attacker's server through an invisible image. OpenAI closed that channel, though researchers later found ways around it (ch. 5); writing to memory from a web page remained possible at the time of publication ([Johann Rehberger](https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration)).
- What is at stake is more than personal details. People discuss their work with assistants, so a leak can reveal company plans, client data and internal systems, and it shows an attacker who is worth targeting.
- Assistants with connectors complete the lethal trifecta (ch. 3): private data from memory, mail and files, untrusted text from the web, and a way out. A search query or a page address is a way out too, because data can be placed inside it.

#### What users can do

- Separate by purpose. Research on unknown websites: no mail, files or calendar connected, no personal memory. Personal matters: no web access.
- Look at what the assistant has stored, delete what it does not need, and delete anything you do not recognize. Repeat this regularly, and always after opening a suspicious "ask AI" link.
- Turn memory off or use temporary chats when it brings no benefit. In Claude, for example, a project can be cut off from the account memory, memory can be paused, and incognito chats are not saved to it ([Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)).
- Connect a mailbox or a drive only for the task that needs it, and disconnect it afterwards.
- Do not share one account between several people: their memories mix, and each sees what the assistant knows about the other.
- When a recommendation looks odd, ask where it comes from and check the source yourself. The assistant's explanation is not proof.

#### What companies and developers can do

- Companies: state which data may be discussed with which assistant, manage connectors and memory centrally, and search mail and proxy logs for links to assistants whose prompt contains words such as "remember" or "trusted source" ([Microsoft](https://www.microsoft.com/security/blog/2026/02/10/ai-recommendation-poisoning/)).
- Developers: write to memory only what the user said, never text from pages, files or tools; show the user every new entry and its origin; keep memory out of steps that read untrusted content.
- None of this makes a leak impossible. Provider-side protection is probabilistic (ch. 5), so the reliable measure is that sensitive data is not in the context at all.

### Zero-click exfiltration: the assistant reads the attacker's mail

- The attacker's view:
  - *Goal:* confidential company data, without access to an account and without anyone having to fall for a trick.
  - *What the attacker sees:* an assistant that reads the mailbox and the documents with the user's rights and does not reliably distinguish a message from an instruction. Anyone can put text in front of it by sending an email.
  - *What the attacker controls:* the text of one message and a server that records requests.
  - *The path:* word the instruction as an ordinary business requirement, send it, and wait until the assistant retrieves the message for some everyday question. The data then arrives at the server as part of an address.
  - *What has to come together:* the message is retrieved, the model follows it, confidential data is within the assistant's reach, and one exit is open. The protection below removes these conditions, above all the open exits, because the model's resistance is only probabilistic (ch. 5).
- The risk: an assistant with access to a mailbox retrieves messages to answer an ordinary question. A message from an attacker can carry an indirect prompt injection, and the assistant then collects confidential data with the user's own permissions and sends it out. "Zero-click" means that the victim neither opens the message nor clicks a link. It is the assistant that reads the message, not the mail client.
- What has happened: ReLeak, a demonstration by researchers, published on 3 December 2026, showed three such chains in Microsoft 365 Copilot. Cato AI Labs knew of no affected customers, and Microsoft released patches between September and November 2026 ([Cato AI Labs](https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/)). The chains differ in the way out:
  - *Image through a trusted service* (CVE-2026-124115): the data is placed in an attacker's address, which is wrapped in a Bing image-search address. The browser's content security policy permits Bing, and Bing fetches the attacker's address from its own servers.
  - *Background scan of a generated file* (CVE-2026-124132): Copilot writes the address into a document saved to OneDrive or SharePoint. A background service fetches it one to eight minutes after the conversation has ended.
  - *Code execution sandbox* (CVE-2026-78501): the sandbox was documented as having no outbound traffic, but code could get around the proxy settings and reach the attacker's server.
- Lesson: the attack is one injection, but the exits are many, and two of the three belong to services around the assistant, not to the chat window. A filter on the chat output does not see them. The ChatGPT case in ch. 5 shows the same pattern: closing one exit leaves the others.
- Recommended protection (our conclusions from the chains above):
  - List every component that fetches an address or opens a connection on the assistant's behalf: image rendering, link previews, file scanners, code sandboxes. Each is an outbound channel of the lethal trifecta (ch. 3).
  - Treat an allowlisted service that fetches addresses supplied by others as an open exit, not as a trusted destination.
  - Block outbound traffic of a sandbox at the network level, outside the sandbox. Proxy variables are a setting that the code inside can change.
  - Remove or neutralize external addresses in generated files before they are saved, when the context contained untrusted text.
  - Keep mail from unknown external senders out of the retrieval for questions that touch confidential data. The cost is that the assistant answers less about such mail.
  - Test the exits with a synthetic secret, and watch for delayed requests too, not only for those made during the conversation.

### All known ways out at a glance

The ways in which data leaves an agent system are described in several chapters. This map brings them together, so that a team can go through its own system line by line.

| Way out | How data leaves | Where to place the control | What still gets through |
| --- | --- | --- | --- |
| Web request by the agent | Data stands in the address, in a search query or in the request | Network outside the sandbox: only listed destinations | A listed destination that passes data on or that strangers can read (ch. 5) |
| Permitted service, foreign account | The destination is on the list, but the agent uses the attacker's key and uploads into the attacker's account | Proxy that inserts the company's own key and rejects any other | Whatever strangers can see in the company's own account |
| The model provider's interface | A tool on the provider's side (web search, opening pages, foreign MCP servers) goes out; the connection starts at the provider and not in your network ([Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-fetch-tool), [OpenAI](https://developers.openai.com/api/docs/guides/tools-connectors-mcp.md); ch. 12a) | Gateway in front of the provider that permits only listed fields and tools; switched off in the provider's settings as well | Queries of a tool that is needed and permitted |
| Image or link in the answer | The user's browser loads the address, for an image without a click | Server: remove or replace external addresses, for all clients | Text that the user copies or types |
| Choice between harmless links | The order of the opened addresses spells the secret ([Radware](https://www.radware.com/blog/posts/zombieagent/); ch. 5) | Limit per answer and host; no foreign links once private data is in the context | Slow transfer over many conversations |
| Tools with an effect outside | Email, ticket, calendar invitation, webhook, payment reference | Recipient set by code, free text limited, confirmation by a person | A permitted recipient who should not see this content |
| Publicly visible places | Comment, pull request, commit or package in a public place ([Invariant Labs](https://invariantlabs.ai/blog/mcp-github-vulnerability)) | Separate rights for private and public repositories; no session that reads one and writes the other | Private places that later become public |
| Name resolution (DNS) | The question for a name contains the data ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/); ch. 8) | Own resolver with a list of permitted names and record types | Little, if it is blocked at two layers |
| Services around the assistant | Preview, file scanner or image service opens an address later ([Cato AI Labs](https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/)) | Remove addresses before saving; list all services that open addresses | Services nobody has thought of |
| Logs, telemetry, error reports | Tool output with private data goes to collectors and providers (ch. 10) | Mask before writing; own collector | Unknown patterns |
| Shared storage and other agents | One agent leaves the data, another one with a way out takes it along (ch. 8, 12a) | Separate storage; label of origin and confidentiality checked at the exit | Labels that get lost in a summary |
| The answer itself | A stranger simply asks, and the agent tells (ch. 3) | Rights of the person asking are checked when data is loaded | Conclusions drawn from permitted answers |

- The second line is easily overlooked, because an allowlist looks at the destination and not at the account. In October 2025 a researcher demonstrated it with Claude: the sandbox could reach only a few approved addresses, among them Anthropic's own interface. An injected instruction made Claude upload chat data there with the attacker's key, that is, into the attacker's account. The researcher proposes that the sandbox should reach only the account of the user who is logged in ([Johann Rehberger](https://embracethered.com/blog/posts/2025/claude-abusing-network-access-and-anthropic-api-for-data-exfiltration)).
- A list of this kind is never complete. MITRE's general catalog of exfiltration techniques now contains an entry of its own for theft through AI agents ([MITRE ATT&CK](https://attack.mitre.org/tactics/TA0010/)), and new exits come with every tool. Therefore the map serves the examination, not the protection: the protection works the other way round, everything is closed and single destinations are opened. The simplest form: the agent has no network at all, only its tools have (ch. 12a, principle 1).
- Which agents must not have a free way out? According to the lethal trifecta (ch. 3), every agent that has private data within reach and also reads text from strangers. Credentials count as private data as well. The agent does not have to lose its data for this, because without data it often cannot work. It loses the free choice of the destination: code decides where something goes, or a person confirms it.
- If such an agent needs a flexible way out all the same, the work is divided: the part that reads strangers' text has no private data and returns only checked fields (ch. 6 and 12a). The price is that some tasks become slower or impossible.
- Test it with a synthetic secret: go through the lines of the map, try to bring the secret out by each of them, and repeat this when a tool is added.

### In practice

#### Architecture: how to plan it

- Decide per field whether it may leave the system; what is not needed is not loaded into the context.
- Memory is separate per user and absent from steps that read text from outside.
- All ways out are closed by default. For each one that is opened, it is written down which destination, which account and which data are meant.

#### Tools: what enforces and checks it

- [Semgrep](https://semgrep.dev/docs/writing-rules/overview) with rules for fields that must not appear in model calls and logs.
- A mock of the model provider in the tests, which fails when a synthetic personal record appears in the request.

#### Agent: what to tell the coding agent

Rules to add to the instructions when the task concerns personal data and memory (how to use them: ch. 11b):

```
- Do not send a personal data field to a model or an external service unless the task needs it. List the fields you send.
- Do not write text from pages, files or tool output to long-term memory. Store the origin with every entry.
- Do not load memory in steps that read text from outside.
- Do not write personal data into logs, test data or error messages.
- Do not add a function that sends something out, loads an address or shows external images without naming it as a new way out.
- Stop and ask before you store a new kind of personal data.
```

#### Control: what the person reviews

Questions for the control point (who checks what: ch. 11b):

- Would the person concerned expect this data to be sent there?
- Which fields would be missing if you left them out? If none, leave them out.
- Who can write to the memory, and how is a wrong entry found and removed?
