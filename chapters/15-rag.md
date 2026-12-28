---
title: "RAG security risks"
chapter: "15"
part: "Part IV. Application areas"
---
# 15. RAG security risks

[RAG](https://arxiv.org/abs/2005.11401) feeds documents from a knowledge base into the model's context, so the knowledge base becomes part of the attack surface.

## Outline

- Knowledge base poisoning ([PoisonedRAG](https://arxiv.org/abs/2402.07867)).
- Security documents (threat model, description of checks, test reports, emergency plans) do not belong in the index: the agent would explain its own controls to anybody who asks. Separate storage without access for the indexing account, and a list of permitted sources instead of forbidden ones (ch. 4c).
- The attacker's view: first find out which sources the system indexes, from public documentation or from the references in its answers ([MITRE ATLAS, Gather RAG-Indexed Targets](https://d3fend.mitre.org/offensive-technique/attack/AML.T0064/)), then change one that outsiders can write to, so that the prepared text is retrieved for a chosen question ([MITRE ATLAS, RAG Poisoning](https://d3fend.mitre.org/offensive-technique/attack/AML.T0070/)). For the design this means: for every indexed source, record who can write to it and who checks the content.
- A poisoned document is a lasting injection. An attacker who knows which topic the agent works on writes the text for exactly this question, and it is retrieved again and again, for all users. Starting the agent anew does not help, because the poison lies in the knowledge base. Therefore two controls: text from outside (customer mail, foreign pages) does not enter the index unchecked, and what the search returns stays untrusted text that gives no right to an action. If the agent also has private data and a way out, the lethal trifecta is complete (ch. 3; ways out: ch. 9).
- Access rights to documents.
