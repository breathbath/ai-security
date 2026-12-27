---
title: "RAG security"
chapter: "15"
part: "Part IV. Application areas"
---
# 15. RAG security

[RAG](https://arxiv.org/abs/2005.11401) feeds documents from a knowledge base into the model's context, so the knowledge base becomes part of the attack surface.

## Outline

- Knowledge base poisoning ([PoisonedRAG](https://arxiv.org/abs/2402.07867)).
- The attacker's view: first find out which sources the system indexes, from public documentation or from the references in its answers ([MITRE ATLAS, Gather RAG-Indexed Targets](https://d3fend.mitre.org/offensive-technique/attack/AML.T0064/)), then change one that outsiders can write to, so that the prepared text is retrieved for a chosen question ([MITRE ATLAS, RAG Poisoning](https://d3fend.mitre.org/offensive-technique/attack/AML.T0070/)). For the design this means: for every indexed source, record who can write to it and who checks the content.
- Access rights to documents.
