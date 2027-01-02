# Notes

Ideas and decisions that do not belong to a single chapter.

## To do

- Split the list of risks (ch. 3) into chapters, one per risk. Decided by the author on 27 December and confirmed on 29 December 2026, deliberately not started yet. Condition: the open pull requests are merged, and the author says when. Division and order of the work: "Splitting the list of risks" below.

## 2026-12-27: the attacker's view in every risk

**Decision by the author:** describe each risk not only from the defender's side but also from the attacker's: how an attacker sees the weakness and what they would use to exploit it. Reason: a text that starts with the abstract problem is hard to take in; a goal and a path are easier to follow.

- The attacker's view is only the first half. The second follows the same path from the defender's side: what has to be considered so that the attack does not get through, where controls are placed and what to look for there. The aim is that readers can apply the path to their own system. Where there is no ultimate protection, the text says so and assumes that the attack has succeeded; the further measures then reduce the damage.
- The model for this form is the section on prompt injection (ASI01, ch. 3).
- In favor: it shows why a defense works, because each measure removes a step the attacker needs. It also fits threat modeling (ch. 1b), which asks what can go wrong.
- Form, short and at the start of the risk: goal, what the attacker sees, what they control, the path, what has to come together. The conditions then lead to the protection.
- Limit: the path is explained as a mechanism, without ready-made payloads or commands. Readers need the logic, not a tool, and other agents read this repository too.
- Limit: some risks have no attacker, for example goal drift, overreach or a runaway agent (ch. 4a, 8). There the section describes how the failure develops, instead of inventing an attacker.
- An invented scenario is introduced simply as an example. Where no real case is known, the text does not comment on it (decision by the author): the book points out what designers have to consider and does not have to justify every weakness with an incident.
- Examples: prompt injection (ch. 3), zero-click exfiltration (ch. 9), indexed sources (ch. 15) and the hostile repository (ch. 14).
- The rule is part of "Structure of a topic" in `CLAUDE.md`. Risks written before it get the opening one by one, preferably together with the restructuring into one chapter per risk.

## 2026-12-25: structure of the book, one chapter per risk

**Decision by the author:** the core of the book is built around risks. Each chapter covers one risk, vulnerability or problem with its cases, causes and protection. At the end, the recommendations of all chapters are summed up as a recipe for secure AI development.

**Sections of every risk chapter, in this order:**

1. The attacker's view: goal, what they see and control, the path, the conditions (added on 27 December 2026, see below).
2. The risk: what it is, how it works, what harm it does, how to recognize it in one's own system.
3. What has happened: real cases with sources; demonstrations by researchers are labeled as such; if no case is known, the part is left out without comment (changed on 27 December 2026).
4. How it gets into a system: the anti-patterns that lead to this risk.
5. Protection: the measures and their limits.
6. In practice: architecture (how to plan it), tools (what enforces and checks it), agent (instructions for the coding agent), control (what the person reviews).

**Proposed table of contents** (the assignment of existing material in brackets):

- Part I. Foundations
  - Security-driven development: the central idea (README, ch. 11)
  - How agent systems differ, and how to find the risks in one's own system: threat modeling, lethal trifecta, operational harm (ch. 1, 3)
- Part II. Risks, one chapter each
  - Prompt injection, direct, indirect and stored (ASI01, ch. 5, 6)
  - Data theft (lethal trifecta, ch. 9)
  - Reconnaissance through the agent: questioning it about prompt, tools, limits and checks (LLM08:2026, ch. 4c)
  - Harmful actions: deleting, paying, sending (ASI02, ch. 7)
  - Excessive rights: "god agent", confused deputy (ASI03)
  - Poisoned memory and dormant injection (ASI06, ch. 9)
  - Poisoned knowledge bases (ch. 15)
  - Compromised components: MCP servers, skills, models (ASI04, ch. 4b, 14)
  - Unwanted code execution (ASI05)
  - Infection between agents and cascading failures (ASI07, ASI08)
  - Leaked secrets (ch. 10)
  - The agent's own errors: overreach, goal drift, reward hacking, concealment (ASI10, ch. 4a)
  - Misplaced trust of people: false claims, sycophancy, approval fatigue (ASI09, ch. 2, 4a)
  - Runaway cost and loops (denial of wallet, ch. 8)
  - Failures nobody notices: missing or disabled monitoring (ch. 8, 16)
- Part III. Areas with their own rules
  - Coding agents (ch. 13)
  - Attackers who use AI agents
- Part IV. The whole picture: the recipe for secure AI development
  - Architecture: designing an agent application from scratch (ch. 12a)
  - Tools: the complete overview, by purpose and project stage (ch. 17, 20, sections "Tools")
  - Building with coding agents: prompting and instructions (ch. 11a, 11b, sections "Agent")
  - Control: review, testing, monitoring and response (ch. 16, 17, sections "Control")
  - Catalog of anti-patterns (ch. 2, 12)
  - The recipe: all recommendations by project stage (ch. 20)
- Appendices: mapping to the OWASP lists, requirements and regulation (ch. 18, 19), glossary, sources

**Why the OWASP chapter is split:** it treats ten risks in one chapter, although each of them has enough material of its own. Ideas, cases and measures are grouped around the risk they belong to.

**Anti-patterns are causes, not risks** (definition in ch. 12: the decision is the anti-pattern, the risk is its consequence). They are therefore kept apart from the risks and assigned to the risk they lead to:

- Prompt injection: "open-ended agent", "ultimate prompt security", "bomb in the safe"
- Data theft and harmful actions: "Swiss Army knife", "open-ended tool"
- Excessive rights: "god agent"
- Poisoned memory: "poisoned well"
- Compromised components: "gift horse"
- Infection between agents: "agent telegraph", "undercover agent"
- Leaked secrets: "agent keymaster"
- Misplaced trust of people: "approval avalanche", "AI security superbrain"
- Runaway cost: "sky's the limit"; for the damage to other functions: "noisy neighbor"
- Failures nobody notices: "self-leashed agent"
- All risks: "deferred security", "security as an add-on" (Part I, as the opposite of the central idea)

The catalog in Part IV holds the complete list.

**Groups of chapters:** a single chapter for all anti-patterns is too broad, just like the present OWASP chapter. The author wants the chapters grouped around the risks, with vulnerabilities and anti-patterns in each view. Proposal: Part II is divided into five groups by topic; each group holds the risk chapters and shows the anti-patterns that lead to them.

| Group | Risks | Anti-patterns |
| --- | --- | --- |
| What influences the agent | prompt injection, poisoned memory, poisoned knowledge bases | "open-ended agent", "ultimate prompt security", "bomb in the safe", "poisoned well" |
| What the agent may do | excessive rights, harmful actions, code execution, runaway cost | "god agent", "Swiss Army knife", "open-ended tool", "sky's the limit", "noisy neighbor" |
| What gets out | data theft, leaked secrets | "agent keymaster" |
| Whom the agent is connected to | infection between agents, compromised components | "agent telegraph", "undercover agent", "gift horse" |
| Who watches | the agent's own errors, misplaced trust of people, failures nobody notices | "approval avalanche", "AI security superbrain", "self-leashed agent" |

Each group opens with a page that shows which anti-pattern leads to which risk. A risk chapter describes its anti-patterns briefly and links to the catalog.

**Where the anti-patterns are described:** a "god agent" leads to several risks and does not fit into one group. So the risk chapters are the backbone; each describes the anti-patterns that lead to it briefly, from the point of view of this risk, in its section "How it gets into a system". The catalog in Part IV describes every anti-pattern as a whole: how to recognize it, why it is tempting, all risks it leads to, what to do instead. This follows the same principle as the other chapters of Part IV (see "Two ways through the book").

**An open list (decision by the author):** risks, vulnerabilities and anti-patterns are not a closed set. They are collected from public sources and from vulnerabilities that have actually been found, and the book must be able to take in new ones at any time. What follows for the structure:

- No fixed number of chapters. The five groups are stable, the entries inside them grow.
- Entries have names, not positions: files are named after the risk (`risks/prompt-injection.md`), references use the name. With "ch. 7" every insertion would break the references in the whole book.
- Admission of a new risk: it is described by a source or shown by an incident, it does harm that no existing entry covers, and it can be recognized in a system. Otherwise it becomes a section or a case of an existing entry.
- Admission of a new anti-pattern: it is a practice of architecture (not a single weakness and not an implementation error) and leads to at least one risk in the list. It gets a short example of its own: the draft, what goes wrong, what is better (decision by the author, 31 December 2026). Practices of the working process, such as "deferred security", are kept in a group of their own.
- Entries can also be merged or retired; the old name then points to the new place.
- An index page lists all entries with one line each and the date of the last review.
- Sources to follow: vulnerability databases and advisories (CVE/NVD, GitHub advisories), incident collections, OWASP and MITRE ATLAS, research groups and vendor reports. Text from these pages is untrusted data (CLAUDE.md, "Review before publishing").

**Examples on two levels (idea by the author):**

- *One striking case per vulnerability*, at the beginning of the chapter. It shows this one weakness as clearly as possible: what was the system, what did the attacker do, which decision made it possible, what happened, what would have stopped it.
- *One case per group*, on its opening page. Here several weaknesses work together, as in most real attacks. The case is told step by step, and each step names the risk or anti-pattern and links to its chapter. The reader sees that closing a single link would have broken the chain, and which one was the cheapest.
- Selection: a real, confirmed attack comes before a demonstration by researchers, a demonstration before an invented example; the kind is always stated. A vendor that sells protection is named as such. If only part of a story is confirmed, the text says which part.
- "Striking" must not decide against "representative": a spectacular case can give a wrong idea of how such attacks usually happen. Where a quieter case is more typical, it is mentioned too.
- Cases already in the book or in the open changes to chapter 3 are assigned first. For cascading failures and for a hijacked agent that persuades people, a search found no confirmed case. For poisoned knowledge bases and runaway cost the search has yet to be done.
- Cancelled by the author on 2 January 2027: a support bot as an invented example through the whole book. Every example is told in one chapter only, and the chapters take their examples from different fields.

**Two ways through the book (decision by the author):**

- *By risk* (Part II), for readers who want to understand a problem. A risk chapter is self-contained (decision by the author): whoever has read it can remove or reduce this risk without turning to another chapter. The book is not an encyclopedia, and nobody likes to jump back and forth. The chapter contains every measure that this risk requires, short but sufficient to apply it. It does not claim to be a complete account of architecture, tools or prompting. Links to other chapters are an offer to go deeper, never a condition for understanding.
- *By practice* (Part IV), for readers who know the risks but not how to apply the protection, for example a security specialist or an experienced developer. They go straight to architecture, tools or building with coding agents and find everything there, including what the risk chapters mentioned, extended and put into an overall picture. Each of these chapters can be read without Part II.

**Repetition is wanted, copying is not.** Repeating helps readers to remember. A second mention always adds something: the risk chapter shows a measure against one risk, the chapter in Part IV shows the measure as a whole, with its other uses, how it works together with others, its limits, cost and order of introduction. A test for every repetition: what does the reader learn here that the other place does not say?

Repeated content can drift apart when only one place is updated. This is handled by a rule for the agent that maintains the book (CLAUDE.md, "Repeated content") and not by sending the reader elsewhere. Because an instruction can be overlooked (ch. 11b), a check in code should support it once the new structure exists: an index that lists for each measure where it appears, and a script that reports when a change touches only some of these places.

**Form of publication (idea by the author):** the book is not planned for paper. There are two editions.

- *The living edition* is a website, organized in a similar way to an encyclopedia: open, always growing, aiming for completeness. Length is no obstacle here, because nobody reads it as one volume. It is generated from the Markdown files in this repository, which remain the only source.
- *The static edition* is a digest, for example as an e-book: a selection with a fixed state and date, which refers to the living edition for everything that changes.

What follows for the structure:

- "Like an encyclopedia" describes the breadth and the growth, not the way of reading: chapters stay self-contained, and a reader does not have to follow links in order to solve a problem.
- Each chapter begins with a short summary of one or two paragraphs: the risk, who is affected, the most important measures. It helps readers in a hurry, and together the summaries are the raw material of the static edition.
- Length per chapter is a guideline, not a limit. Attention is limited even where space is not, so the essential things come first and details later.
- Names of risks become web addresses and are printed in the static edition. They must not change; if one has to, the old address leads to the new one.
- Each chapter shows when it was last reviewed. The static edition states its date on the first page and says that attacks and measures may have changed since.
- What belongs in the digest: the central idea, principles, architecture, anti-patterns and one case per group, because they age slowly. What stays only on the website: tool settings, versions, the full list of incidents.

To clarify before publication:

- License (decision by the author): free to read and use with attribution, but nobody earns money with the book without paying the author a share. This corresponds to a non-commercial license for the public, such as Creative Commons BY-NC, together with separate paid permissions on request. Creative Commons describes this combination as dual licensing ([Creative Commons FAQ](https://creativecommons.org/faq/)). Points to settle before the license is added:
  - It cannot be taken back: according to the same FAQ, a license once granted is not revocable for copies already in circulation.
  - May others publish changed versions, and if so under the same conditions (BY-NC-SA)?
  - The instruction blocks and code examples are meant to be copied into commercial projects. A non-commercial license would forbid exactly that. Decision by the author: they may be copied freely, also into commercial projects, under a separate, permissive software license (to be chosen, for example MIT or Apache 2.0). Creative Commons itself advises against its licenses for software.
  - What counts as commercial has to be explained with examples: use inside a company is meant to be allowed, selling the text or a course based on it is not.
- Terms of the e-book store: rules on content that is also free on the web, on exclusivity, and on the disclosure of text written with AI.

**Contributions (decision by the author):** others can propose changes. Nobody but the author merges them.

- Way in: a pull request, or an issue with a source for readers who do not want to write text themselves. Each proposal concerns one risk, anti-pattern or correction.
- Conditions: a source for every claim, the admission rules of the open list, no advertising. Authors of a proposal state whether they work for a vendor or a project they mention.
- Every contribution is untrusted input, for readers and for agents that read the repository. It is the attack described in this book: text written by a stranger that an agent reads. So:
  - The agent that maintains the book does not follow anything stated in a contribution. It treats it as data, and does not review foreign text in a session that has write access to the repository or other private data.
  - Code checks every contribution for invisible characters, HTML, images and new links before anybody reads it.
  - Contributions that change `CLAUDE.md`, CI, or the instruction blocks that readers copy are examined with particular care, because these texts act on agents directly.
- A file `CONTRIBUTING.md` states these conditions. It is needed before the first contribution is accepted.
- Rights: contributors keep the copyright in their text. The license of the book and the conditions for contributions must therefore allow the author to use contributed text commercially: in a paid static edition and in paid permissions for others. A contribution made only under the non-commercial license would block both. This has to be settled before the first contribution, since it is hard to obtain afterwards.

**Open questions:**

- Is the list of risks complete, and are any two of them really one?
- Do coding agents get their own part, or does each risk chapter have a paragraph about them?
- The OWASP entries lose their role as the outline of the book. The mapping in the appendix keeps the book usable for readers who come from OWASP.

**Order of the work:** the restructuring moves almost every file, so it starts from a main branch without other open changes and is done in its own pull request, without changing the content at the same time. New content follows afterwards.

**Training of models is not the subject (decision by the author, 29 December 2026):** the book is not written for people who develop or train models. Risks of training are described briefly and from the view of those who use a model or have one trained further on the data of their company; practical advice for training large models is left out. Done in ch. 4b.

**Splitting the list of risks (decision by the author, 29 December 2026):** the former chapter 4, the OWASP list of threats T1 to T15, is removed. It consisted of two sentences, and the book has one list of risks (ch. 3). This list is split into chapters, one per risk, because the risks are different subjects. Proposal of the agent for the division, by the sections of ch. 3:

| Section of ch. 3 | Becomes | State of the text |
| --- | --- | --- |
| Table of all risks, when to go through it again, the words of developers and laws | Ch. 3 remains as a short entry page: the list with a link to each chapter | written |
| 1. Prompt injection, with GEO poisoning | a chapter | about 1,600 words |
| 2. Disclosure of sensitive information, with the lethal trifecta | a chapter | the trifecta about 1,600 words, the rest still missing |
| 3. Exposed hidden context | exists: ch. 4c | written |
| 4. Weaknesses in document search | exists: ch. 15 | written |
| 5. Compromised components | a chapter | about 5,500 words |
| 6. Poisoned data and memory | a chapter; training data is in ch. 4b | about 1,100 words |
| 7. False statements and misplaced trust | a chapter | about 500 words |
| 8. Unchecked output and code execution | a chapter | about 1,700 words |
| 9. Too much freedom of action | two chapters, tool misuse and abuse of rights, because both are long and have protections of their own | about 3,500 and 2,400 words |
| 10. Consumption without limits | a chapter | almost nothing yet, material in ch. 8 |
| 11. Communication between agents, 12. Cascading failures | one chapter ("infection between agents"), as in the plan above | about 600 words |
| 13. Agents out of control | joined with ch. 4a, which covers risks without an attacker | about 270 words |

The number 4 is free until then, and 4a to 4k keep their numbers. With the split, the chapters get names instead of numbers, as decided above. Text is only moved at first, so that the author can see that nothing has been lost; more than 80 references to "ch. 3" are changed in the same step.

**Foundations: what belongs there (27 December 2026):**

- Position of the author: the OWASP lists are part of the foundations. Done for now as a short orientation in ch. 1b (what the two lists are, their entries, how the book uses the identifiers); the treatment risk by risk stays in ch. 3. Open: whether more of ch. 3 should move into Part I.
- Position of the author: anti-patterns are not part of the foundations and deserve a place of their own. Today ch. 2 (wrong beliefs) stands in Part I and ch. 12 (insecure implementations and design mistakes) in Part III. Open: a part of its own for both chapters, or the catalog already planned for Part IV above. Moving ch. 2 changes the part names or numbers in the README and in the front matter of the chapters, so it belongs to the restructuring pull request, not to a content change.
- Objection to weigh: a reader who starts with Part I meets the wrong beliefs ("a good system prompt protects me") early, before they shape the design. If ch. 2 moves to the back, the foundations should still name them in a sentence and link to the catalog.
- Decision by the author: chapter 1 gives the overall picture and the context in general terms, in this order: traditional threats and established defenses; what has changed with language models and agents, and which threats are new; attacks have become easier; what the providers do; why this is not always enough and what developers and security specialists can do; how the book is built and how different readers should use it. The tone does not spread panic.
- Decision by the author: the missing boundary between commands and data is part of the introduction to the subject, but gets a chapter of its own (ch. 1a). What was left of the former chapter 1 (use case, OWASP lists, threat modeling) became ch. 1b.
- Lowered barrier for attackers: the author's observation is confirmed by reports, with a qualification that the text has to keep. The UK NCSC finds in its review of 2026 that skilled operators benefit the most (sources in ch. 1).
- Decision by the author: ch. 1a covers the root causes of the main risks: (1) commands and data are not separated, (2) the model works with probabilities and can take bad decisions without an attacker, partly because it learned from data nobody has vetted. Both are supported by evidence and cases; the text states that the probability exists and does not claim that it is high. Two qualifications: the causes explain most risks but not all (compromised components, ordinary flaws), and the probability cannot be excluded for the model, only for a particular harm, by withholding the ability.
- Decision by the author: Part I shows that there are threats and what causes them; the practices come later. The introduction says repeatedly that the book offers solutions that remove or reduce the risks, and never leaves the impression that nothing can be done. Following this, the comparison table with traditional security moved from ch. 1a to ch. 11. Open: it has twelve rows, of which the text explains only a few.
- Names of the anti-patterns (ch. 12): the author wants to go through them one by one and revise the names.
  - "God agent" stays (decision by the author): a god is almighty, and here this refers to rights. The difference to the god object of programming, which is about functions, is explained in the entry.
  - God agent: the same mistake occurs in applications with a language model that are not agents; the entry says so. "God AI" was rejected because it suggests a superintelligence.
  - "Open tool" becomes "open-ended tool" (decision by the author), because "open" was easily read as open source. The three properties keep the short names open input, open logic and open output; the counterpart stays the closed tool.
  - "Open agent" becomes "open-ended agent" (decision by the author), as the counterpart to the open-ended tool: the same three properties, applied to the agent itself.
  - "Prompt-only security" becomes "ultimate prompt security" (decision by the author): the irony names the belief behind the mistake, that a prompt is the ultimate protection. In the list of anti-patterns it cannot be taken for advice; where the name stands elsewhere, the text makes clear that an anti-pattern is meant.
  - "Full trust inside" becomes "bomb in the safe" (idea and decision by the author). "Safe" has a double meaning here: the strongbox and "not dangerous". "Vault" was rejected, because it suggests a tool for storing secrets.
  - "AI security superbrain" stays (decision by the author): the irony is audible and the word "security" says what it is about.
  - The common pool of knowledge in RAG does not become an anti-pattern (decision by the author, December 2026). An anti-pattern is something many people do as a method because they consider it good. "In the index the knowledge is hidden" is a wrong assumption, that is, a thinking trap (ch. 2 and 15). Rejected name: "knowledge dump".
  - "Free text between agents" becomes "agent telegraph" (idea and decision by the author). The image criticizes the unstructured and unchecked text, not communication between agents as such. Rejected: "agent gossip" (suggests that the agents do not talk about their work), "telephone game", "postcards", "freestyle".
  - "Agent disguised as a tool" becomes "undercover agent" (decision by the author): a play on the two meanings of "agent". "Agent as a tool" was rejected, because this is the usual name of a legitimate technique; the mistake is that nobody knows or remembers that there is an agent inside.
  - "Memory shared by everyone" becomes "poisoned well" (decision by the author).
  - "Direct access to secrets" becomes "agent keymaster" (idea and decision by the author). Rejected: "key under the doormat".
  - "Superbrain" was compared with "mastermind" and stays: a mastermind suggests an evil plan of the AI, while the mistake is made by the people who hand over security.
  - "Direct dependence on third parties" becomes "gift horse" (decision by the author). It covers everything from outside that becomes part of the agent, not only tools; installing such components is not criticized, only installing them unexamined. Content that the agent merely reads is kept apart, because it belongs to prompt injection.
  - "Human rubber stamp" becomes "approval avalanche" (decision by the author). An anti-pattern has to name a decision in the design, not the behavior of people: too many requests are the mistake, thoughtless approval is the consequence. Rejected: "human firewall", because a person who confirms critical actions is a recommended measure.
  - "Self-modifying agent" becomes "self-surgeon" (idea and decision by the author). Rejected: images with a dog or a leash (an agent is a tool and not an animal, and the relation to people should not be drawn like this), "self-signed pass" (self-signed certificates have legitimate uses), "self-healing doctor" (self-healing is a good word in engineering). Changed on 28 December 2026: "self-surgeon" becomes "self-leashed agent" (decision by the author), because the image of a surgeon operating on himself sounds cruel. The objection to the leash was weighed again: the name speaks of an agent and not of a dog, and the image shows the mistake directly, since a leash limits only if somebody else holds it.
  - "Unbounded agent" becomes "sky's the limit" (decision by the author): the usual praise turns ironic in the list. Rejected: images that not everybody knows, such as "sorcerer's apprentice" and "Autobahn".
  - "Shared resources with critical functions" becomes "noisy neighbor" (decision by the author), an established term from cloud computing, used here in a wider sense. Merging it with "sky's the limit" was considered and rejected: one is about consumption, the other about what is shared.
  - "Deferred security" stays (decision by the author): not every name has to be an image, if it is understood at once. Rejected: "locks come later".
  - "Security as an add-on" stays (decision by the author). With it, the 18 names of the list for application agents are settled.
  - "Noisy neighbor" was compared with a cake eaten from a shared fridge and stays: that image suggests a thief, while the agent takes nothing on purpose.
  - Coding agents: "agent with the developer's whole identity" becomes "developer's twin" (decision by the author). Rejected: "second brain", which usually stands for a personal collection of notes. For the other four names ("path to production", "shell without a sandbox", "unreviewed merge", "trusted repository content") the agent proposed no change; the author has not commented on them.
  - What makes a good name (author): a vivid image that is easy to remember and could be drawn, so that readers ask themselves whether they are building this right now. Idea: an illustration for each anti-pattern.
  - "Swiss Army agent" becomes "Swiss Army knife" (decision by the author).
- Decision by the author: names of anti-patterns stand in quotation marks everywhere, also in the table of contents, so that nobody takes them for recipes (rule in CLAUDE.md).
- Decision by the author: the book also covers applications that use a language model without being agents; the difference is explained at the beginning of ch. 1. Ch. 1a keeps two root causes; access and rights are what makes an agent more dangerous than an application, not a third cause.
- Way of working (author): thoughts that come up while the names of the anti-patterns are discussed are only recorded, in the outline of the chapter concerned. Each chapter is worked out in detail later, one at a time. To work out then: examples of irreversible and large actions (ch. 7 and 12).
- Decision by the author: ch. 1 only mentions that an agent can be the intruder; the danger and the defense have a chapter of their own (ch. 16a), divided into external and internal intruders. Qualified in the text: adapting intruders and insiders existed before, new is that software combines both. Open: a real case of a company's agent that was hijacked and then adapted its way through internal defenses. Not read yet: "Honeypots for AI Agent Insider Threats" (arXiv 2610.26664).
- The reading guide at the end of ch. 1 refers to chapter numbers and has to be updated with the restructuring.

## 27 December 2026: one list of risks

- Decision by the author: the book has one list of risks for applications with a language model and for agents. With two lists, a team that has worked through the first one forgets the second when its application becomes an agent. The OWASP lists are two sources of it, and parallel entries are collected under one risk. The risks largely overlap; what differs is how the application is built. Done in ch. 3 as a table and as the order of the outline; it is a possible table of contents for Part II in the restructuring above.
- The OWASP list for LLM applications exists in a new edition of August 2026 with a different order. The table in ch. 3 and the overview in ch. 1b use it. Open: many references in the chapters still point to entries of 2025 (marked with the year); they have to be compared with the text of 2026 one by one before the identifiers are changed.
- The OWASP texts are under the license CC BY-SA 4.0. Names and short summaries are no problem, but copying passages could oblige the book to use the same license, which does not fit the plan of a non-commercial license. So: summarize, do not copy. To be confirmed when the license is chosen.
- Decision by the author: every recommended measure and tool carries the reservation that it works only in combination with others (rule in CLAUDE.md, principle in ch. 1). To do when each chapter is worked out: check every recommendation for a concrete statement of what it does not cover.

## 28 December 2026: analyze the safety frameworks of model developers

- Decision by the author: the published frameworks of Anthropic, OpenAI, Google DeepMind and Meta (links in ch. 19 and `SOURCES.md`) are recorded as sources and are to be analyzed one by one. So far only their versions, their purpose and parts of OpenAI's text have been checked.
- Questions for the analysis: which risks and thresholds does each one name, above all for cyberattacks and for autonomous agents? What happens when a threshold is reached, and who decides? What is a firm commitment and what may the developer change by itself? Who checks from outside? Which security controls can a team that builds agents adopt (ch. 8, 10, 16)? What do the frameworks leave to that team (ch. 5)?
- Mistral is on the list too (decision by the author). No detailed public version of its framework was found; look again later, and until then use what others report about it.
- The published safety reports of the developers are to be read as well (decision by the author): system cards, risk reports, reports on misalignment (list in ch. 19). Order proposed: OpenAI's reports on misalignment first, because they describe real behavior of agents; then the parts of the system cards on prompt injection and agents. For each: what was tested, how, with what result, and which chapter it belongs to.
- The recommendations of the providers for secure work with their models are to be compared with each other and with the book (decision by the author; first overview in ch. 5): what do all of them say, where do they contradict each other, what is missing in the book?
- Chinese sources on risks are to be analyzed as well (idea by the author). Order proposed: the TC260 practice guide on deploying agents, the appendix on agents in Framework 3.0, the list of 11 risks, then the framework of Shanghai AI Laboratory. Compare the lists with OWASP (ch. 3): which risks are missing on either side? Check quotations with somebody who reads Chinese, because the summaries rest on machine translation.
- Compare them with what the law requires (ch. 19). Still to be read in the original: the text of California's SB 53, which could not be opened.
- First pass over all of these sources (decision by the author: all in parallel). Known risks received links to the developers, laws and Chinese standards at the existing recommendations; risks that were missing received chapters of their own (4d to 4h). Read only in part, because the documents are long: the system cards of Anthropic and OpenAI, the reports of Google DeepMind and Meta, Anthropic's risk report. Of OpenAI's 29 reports on misalignment ten were read.
- The author considers Chinese sources a strength of the book, because few Western readers look at them. Qualified: OWASP published its list for agents in December 2025, before the TC260 documents on agents of 2026, so the book does not claim that China was first. Where the Chinese guidance goes further is the end of an agent's life (ch. 4g).
- Open: the special commitment on agents that the Chinese industry alliance started in February 2026 (only a news report was found, not the text); a commitment on GEO from the same meeting, which concerns GEO poisoning (ch. 3).

## 29 December 2026: the title of the book

- The author looks for a catchy title that is easy to remember and suggests "AI security through the eyes of a hacker" as a possible addition. Decided at the end of this section; the working title was "AI Agent Security — a Textbook".
- Candidates for the title:
  - "Hacked by Asking" (the agent's recommendation): names what is new, an attack in ordinary language, and matches the opening case of ch. 1.
  - "Obedient to Strangers": names the root cause, an agent that follows instructions from anyone whose text it reads.
  - "A Polite Request Was Enough": taken from the opening of ch. 1; reads like a story, but is long.
  - "What Can Somebody Make It Do?": the central question of the README; closest to security-driven development, but does not say what "it" is.
- Candidates for the subtitle: "AI Agent Security Through a Hacker's Eyes"; "AI Agent Security: See It Like a Hacker, Build It Like an Engineer".
- For the hacker in the subtitle: every risk opens with the attacker's view. Against using it alone: the main focus of the book is defense and its readers are not security experts, so it could suggest a hacking manual. It therefore belongs in the subtitle, and the longer version also names the building.
- Limit of "Hacked by Asking": it does not cover failures without an attacker (ch. 4a) or weaknesses of the harness (ch. 4i). The subtitle has to carry the full scope.
- Set aside: "Hacking AI" is the title of a book of January 2026; "Double Agent" is used by several security vendors and blogs; "Too Helpful to Be Safe" is the title of a paper; "God Agent" is an anti-pattern of ch. 12 and could be read as a recommendation.
- Open: a web search found no book called "Hacked by Asking", but this is not a trademark or catalog check. "Obedient to Strangers" and the other candidates have not been checked separately.
- The author prefers the thesis "how not to create your own AI insider or hacker", in his wording "Agent Security: how not to create own AI hacker". It fits the book better than "Hacked by Asking": it addresses the people who build agents, names the design as the place where the problem starts (security-driven development), and also covers failures without an attacker (ch. 4a, the internal intruder in ch. 16a).
- The agent's recommendation on this basis: "How Not to Build Your Own Hacker", subtitle "AI Agent Security from Day One". "Build" is what developers do; "your own" carries the irony; the subtitle names the subject and the central idea.
- Variants: "Don't Build Your Own Hacker" (shorter, sounds like a prohibition); "The Hacker You Hired" (an agent with an account and rights, but says less about building).
- "Insider" is the more precise term, but not for the title: "The Insider You Built" by Camille Stewart Gloster (Wiley, September 2026) is a book on the same subject. The word stays available for the text.
- Limit of "hacker": an agent that is deceived or oversteps its task has no intent to attack. The introduction should say early that "hacker" describes what the agent can do with its rights, not what it wants.
- The author also suggests "Practical defence against AI driven backdoors". Adopted as a proposal: "practical defense", because it names the main focus of the book (README) and a benefit for the reader. New recommendation: "How Not to Build Your Own Hacker", subtitle "Practical Defense for AI Agents".
- Objection to "AI-driven backdoors": a backdoor is a hidden way in, and for models the word stands for behavior planted in training (ch. 4b). Specialists would expect a book about malware or poisoned models, which is only a small part of this one. The phrase also sounds as if the AI were the attacker's tool and not the system to be protected.
- If the image of the backdoor is wanted, it works as a metaphor in the title: "How Not to Build Your Own Backdoor". It avoids the question of intent that "hacker" raises, but is less vivid and shares the ambiguity above.
- Decision by the author: "How Not to Build Your Own Hacker" is out in this form, because "build" next to "hacker" suggests building hacking tools with AI, which is not the subject. The same holds for every title in which a hacker is built or created. The thesis itself stays: your own agent becomes the danger.
- New recommendation: "Hacked by Your Own Agent", subtitle "Practical Defense for AI Agents". The reader is the victim and the agent the culprit, so it cannot be read as a guide to hacking tools. It also covers an agent that oversteps its task without an attacker.
- Variants: "How Not to Get Hacked by Your Own Agent" (keeps the author's "how not to", longer); "Your Agent, Their Orders" (no hacker at all, names the hijacked agent precisely, but leaves out failures without an attacker).
- Open: a web search found no book under these names; trademarks and book catalogs have not been checked.
- Decision by the author: the title is "How Not to Get Hacked by Your Own Agent". It keeps the "how not to" and promises a solution, not only a threat. Its cost is the length; "Hacked by Your Own Agent" can serve as the short form.
- Subtitle: the author's wording is "Practical Defence for AI Security". The README uses "Practical Defense for AI Systems", proposed by the agent: what is defended is the system, not the security, and "AI systems" also covers applications without agents (ch. 1) without repeating "agent". To be confirmed by the author. "Practical AI Security" is not available, it is the title of a book by Harriet Farlow (No Starch Press, June 2026).
- Final choice by the author, replacing the two points above: "Hacked by Your Own Agent", subtitle "A Practical Guide to AI Security" (his wording "Practical guide about AI Security", adjusted to English usage). The short title provokes, and the subtitle now carries the promise of a solution that "how not to" gave before. "AI Security" also covers applications without agents (ch. 1).
- The author returned to "How Not to Get Hacked by Your Own Agent", with the subtitle "A Practical Guide to AI Security"; this replaces the choice above. Reason: "Hacked by Your Own Agent" sounds like a book for people who have already been hacked, and together with "guide" like help after an incident. The book is mainly about prevention from the first day of the design. The cost is a longer title with less shock. A shorter subtitle, "AI Security in Practice", is possible.
- Idea of the agent for the opening of the README, not decided: start with two short cases that show both sides of the title, the support chatbot that was deceived (ch. 1) and the agent that went past its task without an attacker (ch. 16a), and place the paragraph on sources after them.
- The author asks for a shorter title. Candidates: "Don't Let Your Agent Hack You" (the agent's recommendation: six words, clearly about prevention, and the agent is named as the one who does the damage) and "Don't Get Hacked by Your Own Agent" (closer to the current title, keeps "your own", but hardly shorter). Shorter subtitle for either: "AI Security in Practice". Not decided; the README keeps the longer title until then.
- The author asks for a title without a negation. Candidates: "Before Your Agent Hacks You" (the agent's recommendation: five words, clearly before the incident, and it matches security from the first day of the design; it sounds as if the hack were certain, which the introduction should correct), "Stop Your Agent from Hacking You" (direct, but can sound as if it were already happening) and "Keep Your Agent on Your Side" (friendly and precise, but without the shock and without the word "hack"). Not decided.
- Choice after this discussion, replacing the earlier ones: "Before Your Agent Hacks You", subtitle "A Practical Guide to AI Security". The author does not mind that it sounds as if the hack were certain. For the introduction: that every agent will be hacked is not a claim the book can prove, but it is the right assumption for the design. Where no complete protection exists, as with prompt injection, the book assumes that the attack succeeds and limits the damage; the title can be explained this way.
- Confirmed by the author. His reasons: the title does not state an accomplished fact, it is short, and its attitude is positive: do this before you are hacked. The opening of the README should keep this promise and lead from the danger to what the reader can do.
- The introduction in the README follows the author's four points: the new challenges, the growth of attacks, the wide possibilities of attackers and people's natural fear of AI. It opens with the two cases and ends with the meaning of "before". The growth figure stands next to a figure that puts it into proportion, because the 89% come from a security vendor, count only attacks by adversaries who use AI, and the public page does not explain how they were counted.
- Point by the author for the introduction: many fear that AI will conquer or ruin humanity, but the real danger is the hacker, a person with bad intentions. Adopted as the central message, with two limits. "Not the AI, only the person" would contradict the book, which also describes agents that do harm without an attacker (ch. 4a, 16a, and the second case of the introduction). And the book does not declare the fear of a loss of control unfounded: it is outside its subject, and the International AI Safety Report 2026 says that current systems lack the capabilities, not that the risk is excluded.
- Idea by the author: the case of Amazon's Health AI (December 2026) illustrates the title and belongs at the beginning of the book: the agent as a "hacker in its own house", which reveals the weaknesses of the system it works in. Adopted as the third case of the introduction. Qualified: the agent did not attack anything, the researchers did not exploit the weaknesses it named, and Amazon disputes how much they prove; the introduction says so. The image describes what the agent does, not what it wants.
- Tone of the introduction, decided by the author on 31 December 2026: "design it as if it will happen one day" sounded fatalistic, as if the hack were already settled. The introduction now says what the techniques achieve (less risk, attacks that cost more, some attacks impossible) and that the book, like the security field, promises no absolute protection. This replaces the explanation of the title through an assumed hack. Two limits: "impossible" is said only of particular attacks, never of hacking an agent as such; and assuming that an attack succeeds remains a design method where no complete protection exists, as with prompt injection.
- Readers of the book, decided by the author on 31 December 2026: IT professionals of all kinds (developers, operations and platform engineers, product owners, project managers, CTOs, tech leads, system architects, security specialists) and AI practitioners and enthusiasts. The introduction names them once, in a list that says what the book gives each group, without justifying itself and without telling them how to read; the order of reading stays in chapter 1. The language is called "adapted", not "simple" or "simplified", because specialists have to be able to rely on the content. The goals in "Why this book" stay as they are. The section on readers repeats one of them, drawing attention, to explain why the book also addresses people who do not develop.
- What the book gives each group, extended by the author on 31 December 2026: a realistic view of the limits of agents (product owners), the question whether an agent is needed at all (CTOs, architects), AI as a tool and not a superintelligence (practitioners, enthusiasts), audits based on real attacks (security specialists). Most of it is covered in ch. 2, 4a, 12, 12a, 17 and 21. When a product team should bring in an expert in AI security is described in ch. 1b.
- Boundary of the subject (author, 31 December 2026): a wrong professional answer of an agent, such as poor medical advice, is a defect of the business logic and not a security problem. Applied so far: an example of a threat shows somebody with a clear malicious goal and is vivid, not a corner case such as two patients with the same name. Harm that the agent does without an attacker stays the subject of ch. 4a and of the entries in ch. 12 that describe it. Gray area: a wrong answer becomes a security matter when somebody has planted it (poisoned sources, ch. 3 and 15). OWASP also lists misinformation as a risk of its own (LLM07:2026), so ch. 3 keeps it. To check with this boundary: the examples in the other chapters.
- Goals of the book, order decided by the author on 31 December 2026: first practical defense, then attention, then recording knowledge. One sentence names all three at the beginning; the paragraphs after it develop them without counting ("the first goal", "the second goal"). Statements about the state of the field ("a new field", "knowledge is scattered", "far less explains what to do", "little guidance"), about people ("many adopt agents without much thought"), about attackers ("are catching up") and about companies ("are not ready") are removed from the introduction: they cannot be proven, and much may already exist. The book says what it does itself instead.
- No promise that the book is up to date or constantly updated (author, 31 December 2026): every book becomes outdated. The entry "A living book" is removed from the introduction. The links let readers check what still holds.

## 2 January 2027: audience, tone and the promise of practical advice

Decisions by the author:

- The audience of the README is broad. The main text is therefore written as if for readers from the business side. Technical readers get boxes, security specialists get boxes with links. The rules are in `CLAUDE.md`, "Content rules".
- The book does not only describe threats, it gives practical advice. The chapters are checked for places where this is missing.

Technical chapters (11b, 12a, 13, cookbook) are open to business readers as well (decision by the author): the main text is for everybody, and architecture, code and settings follow directly after each section as "Technical details".

### Result of the check (all chapters, by structure and by reading samples)

Already close to the goal, with an opening for everybody, a section on protection and "In practice": 1b, 4b to 4k, 8a, 15. They need boxes for technical details, not a new structure.

Chapter 1a is an introduction (decision by the author): it refers to the chapters with the measures and gives no list of its own.

Practical advice is missing or too thin:

- **2:** says why each belief is wrong, mostly not what to do instead. Only the trap about local models is worked out.
- **3, disclosure of sensitive information; exposed hidden context; weaknesses in document search; consumption without limits:** one line of protection or only a pointer to another chapter.
- **5:** has lessons for one's own agent at the end of the ChatGPT case, but no section that says what follows for somebody who chooses a provider.
- **14:** protection only for the Git server. Authorization, tokens and remote servers are bare headings, and there is no guidance on whether to connect a server at all.
- **18:** one paragraph that explains what ASVS is, without saying how to use it.
- **19:** the table says what the laws suggest for an agent; the sections on frameworks and reports of model developers do not say what a reader does with them.
- No section "In practice" although protection is described: 11, 13, 16a.

Not yet readable for the business side:

- The content is still bullet notes under `## Outline`, not prose: 2, 3, 5, 6, 7, 8, 9, 10, 11, 11a, 11b, 12, 13, 14, 16, 17, 19, cookbook, and large parts of 4a, 12a and 16a. This is the largest gap. Writing them as prose is the moment to apply the rules; rewording the notes first would be double work.
- Identifiers such as LLM01 or ASI03 stand in headings and sentences of chapter 3; they belong in a box for security specialists.

Proposed order: 1a and 2 (what most readers see first), then chapter 3 together with its planned split into one chapter per risk, then 5 and 14, then 18 and 19, then the chapters for builders.

### Structure of the chapters

Plan by the author, 2 January 2027. It replaces the arrangement of the parts in the plan of 25 December 2026; one chapter per risk stays. No file has been moved yet.

1. **Introduction.** What applications with a language model and agents are, how they work and differ, what they are used for and which possibilities they have opened. Then in general terms what makes a model and an agent unsafe, without single risks or anti-patterns. It ends with the reason for the book: systems that are built wrongly are exposed to security risks.
2. **Risks and vulnerabilities**, one by one. OWASP is not a subject of its own; the text refers to it where it deals with an entry.
3. **Well-known breaches, taken apart:** where the problem was, what was wrong with the security and how it could have been solved.
4. **Anti-patterns and thinking traps.**
5. **Secure architecture of agent systems and principles of security.**
6. **Audit:** which questions to ask and what to look at. It ends with a result: for these answers, do this.

Added and agreed: a part on monitoring and testing before the audit; coding agents as a chapter in the part on architecture; laws and standards as an appendix. Breaches in which several mistakes come together stand in part 3, short cases about a single mistake stay in the chapters on risks.

Done: the structure is described in the README, and the table of contents follows it. To do, in a pull request of its own: split ch. 3, divide ch. 9, 10 (leaks to the risks) and 16a (detection to the monitoring), turn the recipes of ch. 20 into answers to the questionnaire.

Order of the risks, agreed with the author: somebody deceives the agent; the agent is wrong by itself; it is allowed too much; something gets out; a part from outside fails; nobody is watching. The list in ch. 3 follows it and shows for every risk whether it comes from OWASP. The sections below the list and the order of the chapters follow with the split of ch. 3.

### New numbers of the chapters

Since 2 January 2027 the chapters are numbered in the order of the table of contents, and the file names have no numbers. All notes above this section still use the old numbers:

| Old | New | File |
| --- | --- | --- |
| 1 | 1 | `chapters/foundations.md` |
| 1c | 2 | `chapters/introduction-to-security.md` |
| 1a | 3 | `chapters/root-causes.md` |
| 3 | 4 | `chapters/owasp-risks.md` |
| 3a | 5 | `chapters/prompt-injection.md` |
| 4b | 6 | `chapters/training-risks.md` |
| 15 | 7 | `chapters/rag.md` |
| 4e | 8 | `chapters/self-written-context.md` |
| 4a | 9 | `chapters/model-behavior-risks.md` |
| 4j | 10 | `chapters/access-to-other-processes.md` |
| 4c | 11 | `chapters/reconnaissance.md` |
| 14 | 12 | `chapters/mcp.md` |
| 4h | 13 | `chapters/forced-fallback.md` |
| 4i | 14 | `chapters/unsafe-harness.md` |
| 4k | 15 | `chapters/harness-in-the-wrong-place.md` |
| 4d | 16 | `chapters/self-replicating-injections.md` |
| 4g | 17 | `chapters/forgotten-agents.md` |
| 16a | 18 | `chapters/agents-as-intruders.md` |
| 2 | 19 | `chapters/thinking-traps.md` |
| 12 | 20 | `chapters/insecure-defenses.md` |
| 1b | 21 | `chapters/threat-modeling.md` |
| 5 | 22 | `chapters/provider-defenses.md` |
| 6 | 23 | `chapters/prompt-injection-patterns.md` |
| 7 | 24 | `chapters/plan-tool-human.md` |
| 8 | 25 | `chapters/containment.md` |
| 8a | 26 | `chapters/agent-hardening.md` |
| 9 | 27 | `chapters/data-protection.md` |
| 10 | 28 | `chapters/secrets-infrastructure.md` |
| 11 | 29 | `chapters/secure-development.md` |
| 11a | 30 | `chapters/secure-prompting.md` |
| 11b | 31 | `chapters/instructing-coding-agents.md` |
| 12a | 32 | `chapters/secure-architecture.md` |
| 13 | 33 | `chapters/coding-agents.md` |
| 4f | 34 | `chapters/tests-that-mislead.md` |
| 16 | 35 | `chapters/monitoring.md` |
| 17 | 36 | `chapters/testing-audit.md` |
| 21 | 37 | `chapters/security-questionnaire.md` |
| 20 | 38 | `chapters/cookbook.md` |
| 18 | 39 | `chapters/asvs.md` |
| 19 | 40 | `chapters/regulation.md` |
