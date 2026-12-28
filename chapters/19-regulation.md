---
title: "Regulation"
chapter: "19"
part: "Part VII. Requirements and regulation"
---
# 19. Regulation

The [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) (Regulation (EU) 2024/1689, [text](https://artificialintelligenceact.eu/the-act/)) and [GDPR](https://commission.europa.eu/law/law-topic/data-protection/legal-framework-eu-data-protection_en) (Regulation (EU) 2016/679) as applied to agents; data access requirements in sensitive industries — banking, insurance, healthcare (local models as an option and the related trap — chapter 2).

## Outline

### Duty to report incidents: the New York RAISE Act

- The RAISE Act is a law of the state of New York for developers of frontier models, that is, models trained with more than 10^26 operations. It takes effect on 1 January 2027 ([bill S8828](https://www.nysenate.gov/legislation/bills/2025/S8828)). A company that only builds an application on somebody else's model is not a frontier developer in this sense.
- All frontier developers have to report a critical safety incident to an office in the Department of Financial Services within 72 hours of determining that it occurred, or of learning facts that give a reasonable belief that it did. If there is an imminent risk of death or serious injury, an authority has to be told within 24 hours. Developers with more than $500 million in annual revenue also have to publish a safety framework ([bill S8828](https://www.nysenate.gov/legislation/bills/2025/S8828)).
- The definition is narrow. Theft of model weights and loss of control count only if they lead to death or bodily injury. The other two cases are harm from a catastrophic risk that materializes, and a model that deceives its developer to get around controls, outside a test, in a way that materially increases catastrophic risk ([bill S8828](https://www.nysenate.gov/legislation/bills/2025/S8828)).
- Consequence (inference, not legal advice): an ordinary breach, a data leak through prompt injection or an agent that deletes a database falls outside the definition as long as none of the four cases applies. Other duties, such as data protection law, are separate. An incident like EIM1 (ch. 4a), with no reported injury and no sign of malicious intent by the model ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)), would probably not have to be reported either.
- The reports are exempt from public disclosure; from 2028 the office publishes an anonymized annual summary. California's comparable law, SB 53, allows 15 days instead of 72 hours ([Morrison Foerster](https://www.mofo.com/resources/insights/260403-new-york-amends-the-raise-act-to-align-more-closely)).
- Limit for readers of this book: most of what is known about an incident inside a developer comes from the developer. A duty to report changes who is told and when, not who writes the account.

### What the laws mean for the security of an agent

- None of the provisions below was written for agents. The right-hand side is our reading and not legal advice; which provision applies depends on the system and has to be clarified in each case.

| Provision | What it requires | What it suggests for an agent |
| --- | --- | --- |
| [GDPR, Art. 25](https://gdpr-info.eu/art-25-gdpr/) | Data protection by design; by default only the data necessary for the purpose | Narrow tools and only the records of the current case (ch. 3, 9) |
| [GDPR, Art. 32](https://gdpr-info.eu/art-32-gdpr/) | Security appropriate to the risk; regular tests | Encryption, limited access, tests with injections (ch. 10, 17) |
| [EU AI Act, Art. 12](https://artificialintelligenceact.eu/article/12/) | Automatic recording of events, high-risk systems | A log entry for every tool call (ch. 16) |
| [EU AI Act, Art. 14](https://artificialintelligenceact.eu/article/14/) | Effective human oversight, a way to stop the system, high-risk systems | Understandable confirmations and a tested kill switch (ch. 7, 8) |
| [EU AI Act, Art. 15](https://artificialintelligenceact.eu/article/15/) | Protection against poisoned data and models, manipulated inputs, attacks on confidentiality, high-risk systems | Checked components, protected memory, defenses against injection (ch. 3, 6) |

- The three articles of the AI Act apply from 2 December 2027 for the uses in Annex III and from 2 August 2028 for AI in regulated products. The GDPR applies now, whenever an agent processes personal data.
- Reporting in the EU: the Code of Practice for general-purpose AI sets periods for the developers that have signed it, from 2 days for a serious disruption of critical infrastructure and 5 days for a serious cybersecurity breach to 15 days for other serious harm ([Code of Practice, measure 9](https://code-of-practice.ai/?section=safety-security)). In contrast to New York's definition, a breach counts here without an injured person.

### Published safety frameworks of model developers

- Several developers describe in public which severe risks they test their models for and what follows from the result: Anthropic's Responsible Scaling Policy, version 3.4 of 8 July 2026, which calls itself voluntary ([Anthropic](https://www.anthropic.com/responsible-scaling-policy)); OpenAI's Preparedness Framework, version 2 of 15 April 2025 ([OpenAI](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf)); Google DeepMind's Frontier Safety Framework, version 3.1 of 17 April 2026 ([Google DeepMind](https://deepmind.google/frontier-safety/)). OpenAI has a second document that relates its practice to the law of California and the EU ([OpenAI](https://openai.com/index/openai-frontier-governance-framework/)).
- Meta's document is now called Meta Superintelligence Scaling Framework (version 2.1, October 2026; earlier Frontier AI Framework). It covers chemical and biological risks, cybersecurity and loss of control, and considers that whoever has open weights can remove a model's refusals by further training ([Meta](https://research.meta.ai/static/meta-superintelligence-scaling-framework)). For a team that runs an open model itself this means that the refusals of the model are not a security boundary.
- Mistral has a safety framework under the EU Code of Practice, but no meaningfully detailed public version, according to the Future of Life Institute, a non-profit organization that rates developers ([AI Safety Index, Winter 2026](https://futureoflife.org/wp-content/uploads/2026/12/AI-Safety-Index-Winter-2026-Full-Report.pdf)). That a document is not public says nothing about the quality of the protection; it means that outsiders cannot check it.
- What they are useful for here: OpenAI's framework tracks cybersecurity as one of three categories and lists security controls such as least privilege, defense in depth and round-the-clock monitoring ([OpenAI](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf), appendix C.3).
- What they do not give: a statement that an application built on the model is safe. They concern severe risks of the model, not the permissions, tools and data of a particular agent. That part stays with whoever builds the agent.

### Published safety reports of model developers

- A framework says what a developer intends to do; a report says what it found. System cards and model cards appear with a model and describe how it was tested: [Anthropic](https://www.anthropic.com/system-cards), [OpenAI](https://deploymentsafety.openai.com/), [Google DeepMind](https://deepmind.google/models/model-cards/). For Gemini 4 Argon there is a separate safety and security report with a section on indirect prompt injection ([Google DeepMind](https://deepmind-media.storage.googleapis.com/gemini/gemini_4_safety_report.pdf)).
- Meta's report on Muse Spark names weaknesses that matter for agents: adaptive jailbreaks and prompt injection in agentic settings ([Meta](https://arxiv.org/abs/2606.12429)). Shanghai AI Laboratory has published test results based on its framework, among others on agents that extend their own memory and tools ([Shanghai AI Laboratory](https://arxiv.org/html/2602.14457)).
- Reports that are not tied to one model: Anthropic's Risk Reports, published with redactions and reviewed from outside ([Anthropic](https://www.anthropic.com/responsible-scaling-policy)), and OpenAI's reports on misalignment, with 29 cases and three notices on 27 December 2026 ([OpenAI](https://openai.com/safety-alignment/misalignment-reports/)). For this book the second kind is the most useful, because it describes what agents did, for example bypassing network restrictions or suppressing alerts (ch. 16 and 16a).
- How to use them when choosing a model: look for the success rate of indirect prompt injection, the conditions of the test, and whether it was measured with or without additional safeguards. Figures from different developers are comparable only if the test is the same. A low rate is not zero, and an attacker can repeat the attempt.
- Limit: the developer chooses what to test and what to publish.

### Voluntary commitments of the industry

- Seoul, May 2024: 16 companies, later 20, among them Amazon, Anthropic, Google, Meta, Microsoft, Mistral, OpenAI and the Chinese company Zhipu, committed themselves to defining thresholds for severe risks, publishing a safety framework and stopping the development or use of a model if a risk cannot be kept below the threshold ([UK Government](https://www.gov.uk/government/publications/frontier-ai-safety-commitments-ai-seoul-summit-2024/frontier-ai-safety-commitments-ai-seoul-summit-2024)). This explains why the published frameworks (above) resemble each other.
- China, December 2024: 17 companies signed the AI Safety Commitments of the industry alliance AIIA, among them Alibaba, Baidu, DeepSeek, Huawei, Tencent and Zhipu ([report with the list](https://itcloudbd.com/rengongzhineng/13352.html)). A framework of July 2025 with a similar text adds the misuse of advanced AI and international cooperation; the report on it does not name the signatories ([text in Chinese and English](https://www.ithome.com/0/871/842.htm)).
- What the Chinese commitments contain, by degree of concreteness:
  - checkable: a named person responsible for security, attack tests before every release or update, encryption and access control for business data, regular penetration tests, an emergency procedure, publication of the limits of the model;
  - general: agents appear in 2024 only as a field in which risks are to be studied;
  - missing: thresholds, deadlines and consequences of a violation.
- For concrete instructions on agents the documents of TC260 are therefore more useful (next section). The value of the commitments lies elsewhere: they are a public promise that a customer can refer to when asking for test results.
- Limit: signing is not proof of compliance, in Seoul as in China.

### Chinese standards and sources on agents

- TC260, China's national committee for cybersecurity standards, published version 3.0 of its AI Safety Governance Framework on 14 September 2026 ([TC260](https://www.tc260.org.cn/tc260/xwdt1/202609/d513a007d04347f58e483fabaefb34b8.shtml), in Chinese). An appendix on agents follows the life cycle from design to decommissioning. It names prompt injection, tool poisoning, memory poisoning and credentials that are not revoked, and asks for denial by default when an approval fails ([reproduced text](https://www.smartcity.team/policies/%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%94%BF%E7%AD%96%E5%BA%93/ai_safety_governance_framework_v3/), in Chinese).
- A practice guide of July 2026 addresses people who deploy and use personal assistant agents with high privileges. It covers five stages: evaluation, preparation, deployment, use and decommissioning ([TC260](https://www.tc260.org.cn/tc260/tzgg/202607/98b6f259f8a3428b8fe1cfea3c0fb19e.shtml), in Chinese). The last stage is easily forgotten: an agent that is no longer used can leave behind running services, stored memory and valid keys.
- A guide for developers of agent systems was open for comments until 2 October 2026 ([TC260](https://www.tc260.org.cn/tc260/tzgg/202609/e5b82ae7aca244d19d36b39575cbb458.shtml), in Chinese). A research report of March 2026 lists 11 security risks of agents, from hijacking to misuse of tools ([TC260-TR-005-2026](https://www.tc260.org.cn/tc260/ztyj/202608/1b3efb266f1944dcaa4f3b2c93f1bd02/files/9ab38942efc046e6919e76d9c4ff5531.pdf), in Chinese).
- A mandatory national standard for the security of agent applications has been planned since 27 June 2026, with a project period of 18 months. Its topics include identity, system permissions, tool calls, human intervention in high-risk operations, logging and emergency shutdown ([national standards platform](https://std.samr.gov.cn/gb/search/gbDetailedCNF?id=4C5277928DA2411EE06397BE0A0AE436), in Chinese).
- CNCERT, the national computer emergency response team, warned on 10 March 2026 about OpenClaw, an open-source agent that runs on the user's own computer. It named four risks: prompt injection, mistaken actions, poisoned skills and software vulnerabilities ([CNCERT, reproduced by Secrss](https://www.secrss.com/articles/88383), in Chinese).
- Shanghai AI Laboratory and Concordia AI published version 2.0 of their Frontier AI Risk Management Framework in July 2026, also in English. It is written for developers of general-purpose models and compares itself with the TC260 framework and the EU Code of Practice ([Concordia AI](https://concordia-ai.com/research/frontier-ai-risk-management-framework-2-0/)).
- Limit: these documents also serve the goals of Chinese regulation. The practice guide, for example, asks for models that have completed the state filing procedure ([TC260](https://www.tc260.org.cn/tc260/tzgg/202607/98b6f259f8a3428b8fe1cfea3c0fb19e.shtml)), which is a legal requirement and says nothing about resistance to injection. The technical measures can be examined separately from that. The same question, whose goals a document serves, applies to the frameworks of companies.
