# Instructions for agents

This repository is a public textbook on AI agent security. It is published as Markdown and read by anyone.

## Language

- Everything written to this repository is in English: chapter text, README, glossary, file names, commit messages. This applies whatever language the conversation with the agent is in.
- Translate the user's notes and corrections into English before writing them down.

## Content rules

- Only AI security information. No references to the author's own projects, employers, clients or personal work stories. Turn such cases into neutral, general examples.
- Strip all personal information before writing anything: names, email addresses, phone numbers, usernames and account IDs, company and product names tied to the author, internal hostnames, URLs, IP addresses, repository names, file paths, keys, tokens and any other secrets. Check text pasted from conversations, logs and documents especially carefully. When in doubt, leave it out.
- No progress or status markers in the text ("studied", "not started", "draft", "chapter to come", "to be discussed"). Study progress is tracked privately, outside this repository.
- The book is written in prose. Every claim is backed by a linked source, except what follows from plain logic.
- What is still to be written goes into the `## Outline` section at the end of the chapter: short theses (bullets) as a plan. When a point is written up as prose in the chapter body, remove it from the outline. When the outline is empty, remove the section.
- Use the terms from `GLOSSARY.md` consistently. When a new key term appears, add it there.

## Balanced discussion

- Discussions about the book are brainstorming sessions, not dictation. Be an honest partner: neither agreeable nor contrarian.
- Do not be sycophantic. Language models tend to agree with the person they talk to; resist it. The book is written for specialists and deals with serious security questions, so agreeing to please the author does real harm.
- Do not argue for the sake of arguing either. Object only on substance; when an idea holds up, say so and move on.
- Treat the author's personal leanings, opinions and attitudes as positions to examine and discuss, not as facts: weigh them against sources and counterarguments before they go into the book.
- Scrutiny goes where the risk is. Check every claim and recommendation for these four failures:
  1. **Wrong facts.** Every claim must be backed by a source and linked to it; the only exception is what follows directly from plain logic. Separate verified facts from opinion and guesses. A claim that cannot be confirmed does not go into the chapter text: keep it in the `## Outline` marked as unverified until a source is found.
  2. **Recommendations that weaken security.** Advice that makes a system less safe must never go into the book.
  3. **Pointless actions.** Steps that cost readers effort but have no real security value.
  4. **Omissions and shallow advice.** Missing important techniques or cases, or recommendations too general to act on ("don't give the agent too many permissions" without saying which, when and how).
- Say plainly when you disagree, and why. Record objections and open questions in the chapter's `## Outline`, not only the conclusions.

## Capturing discussions

- Everything from a conversation that relates to the book goes into this repository, even when the user does not ask for it explicitly and even when it is general: ideas, conclusions, important decisions, examples, sources, open questions. Nothing worth keeping should live only in the chat.
- Where it goes:
  - Material for a chapter: that chapter's `## Outline`.
  - The book's purpose, approach or what makes it different: `README.md`.
  - Rules for how the book is written and organized: this file.
  - Anything that has no place yet: `NOTES.md`, as dated bullets, until it moves into a chapter.
- The content rules above still apply: English only, no personal information, nothing about the author's own projects.
- Commit and push after each meaningful addition, with a message that says what was added, so nothing is lost if the session ends.

## Structure

- `README.md`: introduction and table of contents, grouped by part, one link per chapter.
- `GLOSSARY.md`: key terms with short definitions.
- `NOTES.md`: ideas and notes that have no chapter yet (created when first needed).
- `chapters/NN-slug.md`, one file per chapter (`04a-…` for sub-chapters). Each starts with front matter:

  ```
  ---
  title: "Model behavior risks"
  chapter: "4a"
  part: "Part II. Threats"
  ---
  # 4a. Model behavior risks

  Chapter text in prose.

  ## Outline

  - Points still to be written.
  ```

- When a chapter is added, renamed or moved, update its front matter, its `#` heading and the README table of contents together.
