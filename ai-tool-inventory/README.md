# AI Tool Inventory Template

A standard template for building and maintaining an inventory of AI tools and AI features used in an organization: what each one is, who owns it, what data it can reach, how it connects, and which controls govern it, with evidence for each.

It's built to answer the audit request that is becoming common:

> "Provide a complete inventory of AI tools in use across your organization, the data each one can access, and the controls you have in place to govern usage."

**Files**
- `README.md`: this guide
- `AI-Tool-Inventory-Template.xlsx`: the working spreadsheet (Instructions, Inventory, Example, Discovery log, Risk rules, Framework mapping)

**Version:** 1.2 (December 2026). See the [changelog](CHANGELOG.md).
**License:** CC BY 4.0. Free to use, adapt and share with attribution.

---

## How to use it (5 steps)

1. **Discover:** check every source in Section 3 and record the date in the *Discovery log* sheet.
2. **Record:** add one row per AI tool or AI feature in the *Inventory* sheet (fields in Section 2).
3. **Tier:** assign a risk tier with the rules in Section 4.
4. **Evidence:** attach evidence for every control claim. A row is complete only when the data-access, connection, permissions, retention and controls fields each link to evidence.
5. **Review:** re-review each tool on its tier's schedule and keep the review dates current.

---

## 1. Scope: what counts as an "AI tool"

Include anything that sends organizational data to, or takes actions through, an AI model:

- Standalone AI applications (chat assistants, writing and image tools)
- **AI features embedded in existing software** (assistants inside office suites, ticketing, CRM, meeting and code tools). These are the most commonly missed; list each one as its own row.
- AI models or APIs called from your own code or products
- AI agents and agent tool connections (for example, MCP servers)
- Browser extensions and developer tools with AI capabilities
- Unapproved tools found in use ("shadow AI"). Record them; don't leave them off.

---

## 2. Inventory fields

| # | Field | Guidance | Allowed values / example |
|---|---|---|---|
| 1 | Tool / feature | Product name; add the feature name if embedded | "Office suite: AI assistant" |
| 2 | Type | Category of tool | Standalone AI app · AI feature in SaaS · API/model in our code · Agent/MCP server · Browser extension · Developer tool |
| 3 | Vendor / model provider | Operating vendor and, if known, the underlying model provider (sub-processor) | |
| 4 | Business owner | Accountable for the business need | Name or role |
| 5 | Technical owner | Administers settings and access | Name or role |
| 6 | Status | Approval state | Approved · Approved with conditions · Under review · Not approved (found in use) · Retired |
| 7 | Users | Groups and approximate count | "Engineering, ~40" |
| 8 | Purpose / use cases | One line | "Meeting summaries" |
| 9 | Data it can reach | Highest data classification it can read or receive | Public · Internal · Confidential · Restricted |
| 10 | How it connects | Integration method | Web upload · SSO login only · OAuth grant · API key · Service account · Local agent (file/shell) · Agent tools (MCP) |
| 11 | Permissions / scopes | Actual scopes granted | "Files: read all; Mail: read" |
| 12 | Can it act? | Highest action capability | Read-only · Can write/send · Can run code |
| 13 | Retention & training | Whether the vendor retains prompts and outputs, for how long, and whether they're used for model training | "No training; 30-day retention" |
| 14 | Data location | Processing and storage region | |
| 15 | Contract | Data processing agreement in place; enterprise vs consumer terms | |
| 16 | Authentication | SSO enforced, MFA, personal accounts blocked | |
| 17 | Controls in place | DLP, admin settings, allowlists, logging, human review before actions | |
| 18 | Logging & monitoring | Where usage and admin logs go, and who reviews them | |
| 19 | Risk tier | From Section 4 | Low · Medium · High |
| 20 | Last review | Date of last access and settings review | YYYY-MM-DD |
| 21 | Next review | Due date per tier | YYYY-MM-DD |
| 22 | Evidence links | Screenshots, exports, contract clauses, tickets | |
| 23 | Open issues | Gap, owner and due date | |

**Evidence standard:** a statement from an administrator is not evidence. Use a settings screenshot, a configuration export, a contract clause or a ticket record, each dated.

---

## 3. Discovery sources

A manually maintained list will be incomplete. Check each source and log the date and result:

1. Identity provider / single sign-on application list and new app sign-ins
2. OAuth grants in the email and office-suite admin console (third-party apps with mail, file or calendar access)
3. Expense reports and corporate card transactions (including reimbursed personal subscriptions)
4. Web proxy, secure web gateway or CASB logs for traffic to AI services
5. Endpoint software inventory (desktop AI apps, local model runners)
6. Managed-browser extension inventory
7. Code repositories and secret stores (AI provider API keys, AI SDK imports)
8. Developer workstation agent and tool-connection configurations
9. Admin consoles and release notes of existing SaaS vendors (AI features enabled by default)
10. A short staff survey ("Which AI tools do you use for work, and for what?")

---

## 4. Risk tiers

| Tier | Criteria (any one is enough) | Review frequency |
|---|---|---|
| **High** | Can reach Confidential or Restricted data · can take actions (send, write, run code) · not approved but in use | Quarterly |
| **Medium** | Internal data only, read-only, approved, SSO enforced | Every 6 months |
| **Low** | Public data only, no integrations | Annually |

**Always High:** a tool that (1) can read private data, (2) processes content from outside the organization (email, web pages, tickets, documents), and (3) can send or write data externally. That combination lets a prompt-injection attack become data exfiltration, even if each capability looks low-risk on its own.

---

## 5. Framework mapping

A starting map for audit conversations. Confirm control identifiers against the edition your auditor uses.

| Requirement | SOC 2 (2017 TSC) | ISO/IEC 27001:2022 | ISO/IEC 42001:2023 | NIST AI RMF 1.0 |
|---|---|---|---|---|
| Inventory exists and is maintained | CC2.1, CC6.1 | A.5.9 | A.4.2–A.4.6 | GOVERN 1.6 |
| Ownership assigned | CC1.3 | A.5.2, A.5.9 | A.3.2 | GOVERN 2.1 |
| Risk tier assigned and reviewed | CC3.2 | Clauses 6.1.2, 8.2 | Clauses 6.1.2, 8.2 | GOVERN 1.3, GOVERN 1.5 |
| Data access understood and classified | CC2.1, C1.1 | A.5.12 | A.4.3 | MEASURE 2.10 |
| Access and permissions controlled | CC6.1–CC6.3 | A.5.15, A.5.18, A.8.3, A.8.5 | A.9.2 | MAP 4.2 |
| Data leaving the organization limited | CC6.7 | A.5.14, A.8.12 | A.9.2 | MAP 4.2 |
| Tool actions limited and overseen | CC6.3 | A.5.3, A.5.15 | A.9.3 | GOVERN 3.2, MAP 3.5 |
| Third-party / vendor terms | CC9.2 | A.5.19–A.5.23 | A.10.2, A.10.3 | GOVERN 6.1, MANAGE 3.1 |
| Monitoring and logging | CC7.2 | A.8.15, A.8.16 | A.6.2.6, A.6.2.8 | MEASURE 2.4 |
| Approval and change control | CC8.1 | A.8.32 | A.6.2.5, A.6.2.6 | MANAGE 1.1, MANAGE 4.1 |
| Acceptable-use policy | CC2.2, CC5.3 | A.5.10 | A.2.2, A.9.2, A.9.4 | GOVERN 1.2, GOVERN 3.2 |
| Retired tools removed | CC6.2, CC6.3 | A.5.18, A.8.10 | A.6.2.6 | GOVERN 1.7 |

### Why each one is mapped

- **Inventory exists and is maintained:** The 2022 points of focus for CC2.1 and CC6.1 cover keeping records of system components and an inventory of information assets. GOVERN 1.6 is the NIST outcome for inventorying AI systems.
- **Ownership assigned:** All four cover assigned roles and responsibilities. A.5.9 also asks for asset owners.
- **Risk tier assigned and reviewed:** Tiering is a risk assessment. The ISO requirements are in the main clauses, not Annex A.
- **Data access understood and classified:** These cover classifying information and recording the data an AI system uses. MEASURE 2.10 covers privacy risk. C1.1 applies only if confidentiality is in the SOC 2 scope.
- **Access and permissions controlled:** These cover granting, limiting and removing access, and signing in securely. A.9.2 and MAP 4.2 are broader: responsible-use processes and documented risk controls.
- **Data leaving the organization limited:** CC6.7 and A.8.12 cover data loss prevention. The two AI frameworks have no direct equivalent, so these are the closest fit.
- **Tool actions limited and overseen:** This is for tools that can send, write or run code. The NIST outcomes cover human oversight. CC6.3 and A.5.3 cover least privilege and separation of duties.
- **Third-party / vendor terms:** All four cover supplier risk and responsibilities.
- **Monitoring and logging:** These cover logs, monitoring for anomalies, and watching AI systems in production.
- **Approval and change control:** MANAGE 1.1 is the decision to go ahead with a system. MANAGE 4.1 includes change management after deployment.
- **Acceptable-use policy:** CC5.3 covers setting expectations through policy, and CC2.2 covers communicating them.
- **Retired tools removed:** These cover removing access and deleting data. GOVERN 1.7 covers decommissioning AI systems.

### How this was checked

Last checked December 22, 2026.

- **SOC 2:** checked against the text of the 2017 Trust Services Criteria with the 2022 points of focus.
- **NIST AI RMF:** checked against the framework text published by NIST.
- **ISO/IEC 42001:** checked against published control lists and the [crosswalk hosted by NIST](https://airc.nist.gov/docs/NIST_AI_RMF_to_ISO_IEC_42001_Crosswalk.pdf), which Microsoft wrote against the final draft of the standard.
- **ISO/IEC 27001:** checked against published lists of the Annex A control titles.

The ISO standards are sold under license, and the ISO columns have not been checked against licensed copies.

**SOC 2 may change.** The AICPA has [proposed new criteria](https://www.journalofaccountancy.com/news/2026/oct/aicpa-proposes-improvements-to-soc-2-trust-services-criteria) that would renumber many of these. Comments are open until January 15, 2027. If approved, they would apply to engagements beginning on or after December 31, 2027. This template uses the 2017 criteria until new ones are final.

---

## 6. Audit evidence package

1. Dated export of the inventory
2. Discovery log (sources checked, dates, who checked)
3. Evidence folder, one subfolder per High-tier tool
4. AI acceptable-use policy and the approval workflow
5. Review log with open issues, owners and due dates

---

*Version 1.2 · CC BY 4.0*
