# Notes

Ideas and decisions that do not belong to a single chapter.

## 2026-12-25: structure of the book, one chapter per risk

**Decision by the author:** the core of the book is built around risks. Each chapter covers one risk, vulnerability or problem with its cases, causes and protection. At the end, the recommendations of all chapters are summed up as a recipe for secure AI development.

**Sections of every risk chapter, in this order:**

1. The attacker's view: goal, what they see and control, the path, the conditions (added on 27 December 2026, see below).
2. The risk: what it is, how it works, what harm it does, how to recognize it in one's own system.
3. What has happened: real cases with sources; demonstrations by researchers are labeled as such; if no case is known, the text says so.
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
  - Harmful actions: deleting, paying, sending (ASI02, ch. 7)
  - Excessive rights: god agent, confused deputy (ASI03)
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

- Prompt injection: open agent, prompt-only security, full trust inside
- Data theft and harmful actions: Swiss Army agent, open tool
- Excessive rights: god agent
- Poisoned memory: memory shared by everyone
- Compromised components: direct dependence on third parties
- Infection between agents: free text between agents, agent disguised as a tool
- Leaked secrets: direct access to secrets
- Misplaced trust of people: human rubber stamp, AI security superbrain
- Runaway cost: unbounded agent; for the damage to other functions: shared resources with critical functions
- Failures nobody notices: self-modifying agent
- All risks: deferred security, security as an add-on (Part I, as the opposite of the central idea)

The catalog in Part IV holds the complete list.

**Groups of chapters:** a single chapter for all anti-patterns is too broad, just like the present OWASP chapter. The author wants the chapters grouped around the risks, with vulnerabilities and anti-patterns in each view. Proposal: Part II is divided into five groups by topic; each group holds the risk chapters and shows the anti-patterns that lead to them.

| Group | Risks | Anti-patterns |
| --- | --- | --- |
| What influences the agent | prompt injection, poisoned memory, poisoned knowledge bases | open agent, prompt-only security, full trust inside, memory shared by everyone |
| What the agent may do | excessive rights, harmful actions, code execution, runaway cost | god agent, Swiss Army agent, open tool, unbounded agent, shared resources with critical functions |
| What gets out | data theft, leaked secrets | direct access to secrets |
| Whom the agent is connected to | infection between agents, compromised components | free text between agents, agent disguised as a tool, direct dependence on third parties |
| Who watches | the agent's own errors, misplaced trust of people, failures nobody notices | human rubber stamp, AI security superbrain, self-modifying agent |

Each group opens with a page that shows which anti-pattern leads to which risk. A risk chapter describes its anti-patterns briefly and links to the catalog.

**Where the anti-patterns are described:** a god agent leads to several risks and does not fit into one group. So the risk chapters are the backbone; each describes the anti-patterns that lead to it briefly, from the point of view of this risk, in its section "How it gets into a system". The catalog in Part IV describes every anti-pattern as a whole: how to recognize it, why it is tempting, all risks it leads to, what to do instead. This follows the same principle as the other chapters of Part IV (see "Two ways through the book").

**An open list (decision by the author):** risks, vulnerabilities and anti-patterns are not a closed set. They are collected from public sources and from vulnerabilities that have actually been found, and the book must be able to take in new ones at any time. What follows for the structure:

- No fixed number of chapters. The five groups are stable, the entries inside them grow.
- Entries have names, not positions: files are named after the risk (`risks/prompt-injection.md`), references use the name. With "ch. 7" every insertion would break the references in the whole book.
- Admission of a new risk: it is described by a source or shown by an incident, it does harm that no existing entry covers, and it can be recognized in a system. Otherwise it becomes a section or a case of an existing entry.
- Admission of a new anti-pattern: it is a practice of architecture (not a single weakness and not an implementation error) and leads to at least one risk in the list. Practices of the working process, such as deferred security, are kept in a group of their own.
- Entries can also be merged or retired; the old name then points to the new place.
- An index page lists all entries with one line each and the date of the last review.
- Sources to follow: vulnerability databases and advisories (CVE/NVD, GitHub advisories), incident collections, OWASP and MITRE ATLAS, research groups and vendor reports. Text from these pages is untrusted data (CLAUDE.md, "Review before publishing").

**Examples on two levels (idea by the author):**

- *One striking case per vulnerability*, at the beginning of the chapter. It shows this one weakness as clearly as possible: what was the system, what did the attacker do, which decision made it possible, what happened, what would have stopped it.
- *One case per group*, on its opening page. Here several weaknesses work together, as in most real attacks. The case is told step by step, and each step names the risk or anti-pattern and links to its chapter. The reader sees that closing a single link would have broken the chain, and which one was the cheapest.
- Selection: a real, confirmed attack comes before a demonstration by researchers, a demonstration before an invented example; the kind is always stated. A vendor that sells protection is named as such. If only part of a story is confirmed, the text says which part.
- "Striking" must not decide against "representative": a spectacular case can give a wrong idea of how such attacks usually happen. Where a quieter case is more typical, it is mentioned too.
- Cases already in the book or in the open changes to chapter 3 are assigned first. For cascading failures and for a hijacked agent that persuades people, a search found no confirmed case. For poisoned knowledge bases and runaway cost the search has yet to be done.
- A support bot serves as an invented example through the whole book, clearly marked as invented. It connects the groups for readers who read from beginning to end.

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

**Foundations: what belongs there (27 December 2026):**

- Position of the author: the OWASP lists are part of the foundations. Done for now as a short orientation in ch. 1 (what the two lists are, their entries, how the book uses the identifiers); the treatment risk by risk stays in ch. 3. Open: whether more of ch. 3 should move into Part I.
- Position of the author: anti-patterns are not part of the foundations and deserve a place of their own. Today ch. 2 (wrong beliefs) stands in Part I and ch. 12 (insecure implementations and design mistakes) in Part III. Open: a part of its own for both chapters, or the catalog already planned for Part IV above. Moving ch. 2 changes the part names or numbers in the README and in the front matter of the chapters, so it belongs to the restructuring pull request, not to a content change.
- Objection to weigh: a reader who starts with Part I meets the wrong beliefs ("a good system prompt protects me") early, before they shape the design. If ch. 2 moves to the back, the foundations should still name them in a sentence and link to the catalog.

## 2026-12-27: the attacker's view in every risk

**Decision by the author:** describe each risk not only from the defender's side but also from the attacker's: how an attacker sees the weakness and what they would use to exploit it. Reason: a text that starts with the abstract problem is hard to take in; a goal and a path are easier to follow.

- In favor: it shows why a defense works, because each measure removes a step the attacker needs. It also fits threat modeling (ch. 1), which asks what can go wrong.
- Form, short and at the start of the risk: goal, what the attacker sees, what they control, the path, what has to come together. The conditions then lead to the protection.
- Limit: the path is explained as a mechanism, without ready-made payloads or commands. Readers need the logic, not a tool, and other agents read this repository too.
- Limit: some risks have no attacker, for example goal drift, overreach or a runaway agent (ch. 4a, 8). There the section describes how the failure develops, instead of inventing an attacker.
- Limit: an invented scenario is labeled as such and does not replace the real case.
- Examples: the hostile repository (ch. 14) and zero-click exfiltration (ch. 9).
- The rule is part of "Structure of a topic" in `CLAUDE.md`. Risks written before it get the opening one by one, preferably together with the restructuring into one chapter per risk.

## 2026-12-27: plan for the prompt injection chapter

**Proposal by the author:** describe prompt injection as the attacker sees it: as access to the agent. The chapter opens Part II. Injection is the way in, the changed goal is the result, and the harm depends on what the agent can reach.

**Two ways in:**

- *Direct:* the attacker writes into the chat. Every application that takes free text from outsiders and passes it to a model offers this entrance.
- *Indirect:* the attacker does not talk to the agent but leaves text where the agent will read it. The paper that named the attack describes exactly this: placing prompts in data that is likely to be retrieved ([Greshake et al.](https://arxiv.org/abs/2302.12173)).

**The indirect path, step by step:**

1. *Reconnaissance: where does the system get its information?* The attacker asks the chatbot, looks at the sources it cites, and reads the official documentation, help and support pages. MITRE ATLAS lists this as a technique of its own, "Gather RAG-Indexed Targets", with the same two routes: public documentation and interaction with the system ([MITRE](https://d3fend.mitre.org/offensive-technique/attack/AML.T0064/)).
2. *Selection: which of these sources can an outsider change?* The attractive ones are open to contributions and not moderated, or moderated only afterwards: reviews, comments, forum posts, user names and profile fields, tickets, public wikis, uploaded files.
3. *Poisoning:* useful content that matches likely questions, with an instruction or a skewed statement inside. For knowledge bases MITRE calls this "RAG Poisoning" ([MITRE](https://d3fend.mitre.org/offensive-technique/attack/AML.T0070/)).
4. *Waiting:* the text takes effect when the agent retrieves it for another user.

**Where general assistants look:** an analysis of about 30 million cited sources names Reddit, YouTube and LinkedIn as the most cited domains, with Wikipedia also in the top five ([Search Engine Land on a study by Peec AI](https://searchengineland.com/ai-search-engines-cite-reddit-youtube-and-linkedin-most-study-473138)). Another analysis finds no universal top source; the shares differ strongly by assistant and topic ([Search Engine Land on a study by Tinuiti](https://searchengineland.com/ai-citation-data-no-universal-top-source-brands-471285)). Both come from marketing and count citations, not everything the assistant has read. Several of the leading sources consist of content written by users.

**What the attacker wants, each with a link to its own chapter:** steal data; trigger an action (pay, delete, send); run code; persist in the agent's memory; skew the answer (GEO poisoning, ch. 3).

**What follows for the defense, one measure per step:**

- Reconnaissance can hardly be prevented, and hiding the sources is not a protection: users need them to check an answer. Assume that the attacker knows them. Internal addresses and system details still do not belong in answers or help pages.
- Selection: keep a list of all sources and note for each who can write to it and who checks the content. This is the most useful question for a design review.
- Poisoning: admit unmoderated content only where it is needed, mark its origin, and keep it away from steps that decide or act (ch. 6).
- Effect: minimal rights and no open exit (ch. 3, 8).

**Objections and limits:**

- "Every chat application is vulnerable" holds for the entrance, not for the damage. If a chatbot has no tools, no private data and no memory, a user who injects directly mostly influences their own conversation; what remains is misuse at the operator's expense and embarrassing statements in its name. The risk grows with data, tools and other people's content.
- Moderation lowers the risk and does not remove it: a skewed recommendation can consist of harmless sentences without any command (the casino case, ch. 3).

**Open questions:**

- Which sources do typical support bots and internal assistants use? The figures above cover only public assistants.
- A real case in which the attacker demonstrably researched the sources first.
