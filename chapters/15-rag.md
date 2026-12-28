---
title: "RAG security risks"
chapter: "15"
part: "Part IV. Application areas"
---
# 15. RAG security risks

[RAG](https://arxiv.org/abs/2005.11401) feeds documents from a knowledge base into the model's context, so the knowledge base becomes part of the attack surface.

## Outline

Order of the chapter: what RAG is, how such a system is built and where it can be attacked, the risks with the attacker's path, protection, "In practice".

**What RAG is, seen from the side of security**

- Short general explanation: documents are cut into pieces, converted into numbers (embeddings) and stored in an index; for a question the system looks for similar pieces and puts them into the request to the model.
- Each step of this chain is a place of attack: the source, the import, the index, the search, the request to the model, the answer. The model does not reliably distinguish a text that was found from an instruction (ch. 2).

**Thinking trap: "in the index the knowledge is hidden"**

- In ordinary applications it is established practice to decide which data is visible to whom. With RAG the knowledge often lands in one common pool, in the hope that the model will find what is needed. Nobody decides any more who may see what.
- Two beliefs support this: knowledge that has been converted into vectors is no longer readable, and knowledge behind an agent is better protected than a file. Both are wrong. A large part of the text can be recovered from embeddings ([LLM09:2026](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM09_VectorAndEmbeddingWeaknesses.md)), and the agent hands out the content by itself, because that is its task.
- Rule: whatever is in the index counts as published to everybody who may ask the agent. If the agent is public, that is the internet. The exception is an index in which code checks the rights of the person asking for every search.
- It is worse than a published file: an attacker used to have to copy large amounts of data and find their way through unknown structures. Here the victim's own agent does this work: it searches, summarizes and highlights, in answer to ordinary questions. The harm therefore begins with a question and not with a break-in.

**Risks**

1. Sensitive data handed out through ordinary questions. Private documents get into the index by mistake, because of a wrong folder, rights that are too wide during import, or passwords and personal data inside otherwise harmless documents. No attack technique is needed. Protection begins before the index: a list of permitted sources, cleaning during import, and not the hope that the model keeps quiet.
2. Documents of others in the answer. The search does not check the rights of the person asking, or checks them only after the search (ch. 3).
3. Deleted and withdrawn, but still in the index. The document was deleted in the source or access was withdrawn, but the copy in the index still answers, often with an old state of the rights. It resembles the forgotten agent (ch. 4g): nobody thinks of it, and it still works. Data that has to be erased by law has to be erased in the index too (legal source still to be checked, unverified). Outdated content alone, without this, is a question of quality and not of security.
4. Knowledge base poisoning ([PoisonedRAG](https://arxiv.org/abs/2402.07867)): a false fact is enough, no instruction is needed.
5. Instruction in a document. A poisoned document is a lasting injection. An attacker who knows which topic the agent works on writes the text for exactly this question, and it is retrieved again and again, for all users. Starting the agent anew does not help, because the poison lies in the knowledge base. Therefore two controls: text from outside (customer mail, foreign pages) does not enter the index unchecked, and what the search returns stays untrusted text that gives no right to an action. If the agent also has private data and a way out, the lethal trifecta is complete (ch. 3; ways out: ch. 9).
6. Manipulated ranking: a text is written so that it is found first for certain questions, similar to search engine optimization.
7. The agent writes into the knowledge base itself, and one successful injection stays there (compare "poisoned well", ch. 12).
8. The index is reachable without a login or can be copied (frequency and cases: unverified).
9. The programs that read PDF or Word files during import have vulnerabilities of their own (cases: unverified).

- The attacker's view: first find out which sources the system indexes, from public documentation or from the references in its answers ([MITRE ATLAS, Gather RAG-Indexed Targets](https://d3fend.mitre.org/offensive-technique/attack/AML.T0064/)), then change one that outsiders can write to, so that the prepared text is retrieved for a chosen question ([MITRE ATLAS, RAG Poisoning](https://d3fend.mitre.org/offensive-technique/attack/AML.T0070/)). For the design this means: for every indexed source, record who can write to it and who checks the content.
- Security documents (threat model, description of checks, test reports, emergency plans) do not belong in the index: the agent would explain its own controls to anybody who asks. Separate storage without access for the indexing account, and a list of permitted sources instead of forbidden ones (ch. 4c).

**Open**

- Cases that really happened, for each risk; so far none has been checked.
- Whether the common pool becomes an anti-pattern of its own in ch. 12.
