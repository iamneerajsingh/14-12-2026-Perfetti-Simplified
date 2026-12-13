# Copilot foundations – introduction and "what to use when"
*Blocks 1 and 2 – 25 minutes*

## 1. What is Microsoft 365 Copilot? (15 min)

**One sentence:** Microsoft 365 Copilot is an AI assistant that works *inside* the apps you already use, grounded in **your** work – your emails, chats, meetings and files – and it respects the permissions you already have.

### Three ideas to remember

| Idea | What it means for PVM |
|---|---|
| **Grounding** | Copilot answers from your work data (Microsoft Graph / Work IQ) plus the web when allowed. Ask "using the MIS pack in my OneDrive…" and it reads that file, not the internet. |
| **Permissions are respected** | If you cannot open the payroll file, Copilot cannot read it for you either. Sensitivity labels travel with the content. |
| **You stay in control** | Copilot proposes; you review, edit and decide. It shows references so you can check where an answer came from. |

### Chat vs. apps vs. agents

```
                      ┌─────────────────────────────────────────────┐
  Ask & get an answer │ Copilot Chat          – quick Q&A, drafts     │
                      ├─────────────────────────────────────────────┤
  Work inside a file  │ Copilot in Word / Excel / PowerPoint / Outlook│
                      ├─────────────────────────────────────────────┤
  Deep thinking       │ Researcher – multi-source research report     │
                      │ Analyst    – reasoning + code over raw data   │
                      ├─────────────────────────────────────────────┤
  Delegate the work   │ Copilot Cowork – plans, acts across apps,     │
                      │ hands back finished files, runs on a schedule │
                      └─────────────────────────────────────────────┘
```

### Live demo (3 min)
Prompt in Copilot Chat (Work mode):
> Summarise the AI training & AI Ambassadors email thread. List the Finance business cases and the HR areas, and tell me which ones need Excel and which need a document.

*Talking point:* the same question in Web mode cannot see the email – that is grounding.

### A good prompt has four parts – **GCSE**

| Part | Example (Finance) |
|---|---|
| **G**oal | Draft the November management letter commentary |
| **C**ontext | Use PVM_FIN_MIS_Pack_FY27_Nov2026.xlsx and last month's letter |
| **S**ource | Only the PnL_by_Family and Opex sheets |
| **E**xpectations | 3 paragraphs, INR crore, one decimal, variances vs budget and LY, plain English |

## 2. What to use when (10 min)

| If you need to… | Use | Why | PVM example |
|---|---|---|---|
| Get a quick answer, rewrite a mail, brainstorm | **Copilot Chat** | Fast, conversational | "Rewrite this reminder to plant HR in a friendlier tone" |
| Create or edit inside a document | **Copilot in Word** | Works on the open doc, keeps format | Draft a JD from hiring-manager notes |
| Turn content into slides | **Copilot in PowerPoint** | Builds a deck from a file or prompt | HR leadership attrition deck; IBP RR deck |
| Manage mail and meetings | **Copilot in Outlook** | Summarise threads, draft replies, coach tone | Reply to the GST auditor's query |
| Research a topic across web + your files, with citations | **Researcher** | Multi-step, longer reasoning, report with sources | "What changed in GST ITC rules this year and how does it affect our reconciliation?" |
| Analyse raw data, find patterns, run calculations | **Analyst** | Reasons step-by-step and writes/ runs code on your files | Attrition drivers; state-wise TB from the purchase register |
| Work inside a workbook – formulas, pivots, charts, what-if | **Copilot in Excel** | Changes the workbook itself | Add an IDS scenario; build a pivot |
| Get a whole multi-step job done across apps, repeatedly | **Copilot Cowork** | Plans, acts across Outlook/Teams/Word/Excel/PPT, hands back files, schedules | Prepare the monthly management letter every month on working day 5 |
| Build an agent for a whole team or a business process | **Copilot Studio** | Governed, shareable agents with connectors | A GST helpdesk agent for all plant accountants (future phase) |

### Decision game (3 min)
Ask the room – *which tool?*
1. "Find all invoices for these 10 MIRO numbers and tell me which are missing." → **Cowork** (multi-step, across folders) or **Analyst** if the files are attached.
2. "Explain the drop in Alpenliebe margin this month." → **Analyst** (or Copilot in Excel on the MIS file).
3. "Draft a warm offer-acceptance email to a candidate." → **Copilot in Outlook**.
4. "Compare FMCG attrition benchmarks in India with our numbers." → **Researcher**.
5. "Every Monday, send me a summary of the HR helpdesk mailbox." → **Cowork scheduled task**.

### Responsible AI – the 30-second version
- Copilot can be confidently wrong. **Check numbers, laws and tax positions.**
- **People decisions stay with people** – no AI ranking of employees or candidates.
- **Use only approved data locations**, respect labels, and keep audit evidence of what you verified.
