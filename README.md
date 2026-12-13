# Perfetti Van Melle India – Microsoft 365 Copilot Hands-on Workshop
### HR & Finance AI Ambassadors | In-person | Monday 14 December 2026, 13:00–16:00 IST

> **All sample data in this repository is fictitious.** It was created for this workshop to look like Perfetti Van Melle India work (plants, depots, brands, MIRO documents, GST registrations), but no number, name or GSTIN is real. **Do not upload real PVM employee, payroll, vendor or tax data into a training/lab tenant.**

---

## What you will learn

By the end of this session you will be able to:

1. Explain what Microsoft 365 Copilot is and how it is grounded in your work data.
2. Choose the right tool for the job – Copilot Chat, Copilot in the apps, **Researcher**, **Analyst**, **Copilot in Excel** or **Copilot Cowork**.
3. Draft HR and Finance content with Researcher, Word, PowerPoint and Outlook.
4. Analyse HR and Finance data with the Analyst agent and Copilot in Excel.
5. Delegate a multi-step piece of work to Copilot Cowork, turn it into a reusable **skill** and set it to run on a **schedule**.

## Agenda (180 minutes)

| Time (IST) | Min | Block | Theory / Demo / Hands-on |
|---|---|---|---|
| 13:00 – 13:15 | 15 | **1. Introduction to Microsoft 365 Copilot** | Theory + 1 live demo |
| 13:15 – 13:25 | 10 | **2. What to use when** | Theory + decision game |
| 13:25 – 14:10 | 45 | **3. Draft content – Researcher, Word, PowerPoint, Outlook** | 10 theory · 10 demo · 20 hands-on · 5 share-out |
| 14:10 – 14:55 | 45 | **4. Analyse data – Analyst agent & Copilot in Excel** | 10 theory · 10 demo · 20 hands-on · 5 share-out |
| 14:55 – 15:05 | 10 | Break | |
| 15:05 – 15:50 | 45 | **5. Automate with Copilot Cowork** | 10 theory · 10 demo · 20 hands-on · 5 share-out |
| 15:50 – 16:00 | 10 | Wrap-up – AI Ambassador next steps, Q&A | |

## Choose your track for every hands-on block

| Track | Who | What you do |
|---|---|---|
| **HR** | HR team | Follow [labs/HR-Lab-Guide.md](labs/HR-Lab-Guide.md) with the files in `sample-data/HR` |
| **Finance** | Finance team | Follow [labs/Finance-Lab-Guide.md](labs/Finance-Lab-Guide.md) with the files in `sample-data/Finance` |
| **Official lab (AB-6008)** | Anyone using the Skillable lab environment | In block 5, run the official *Delegate work with AI* exercises (see the mapping below) |
| **Bring your own use case** | Anyone who brought a business case | Use [labs/Bring-Your-Own-Use-Case.md](labs/Bring-Your-Own-Use-Case.md) – sanitised data only |

You can **follow along** with the trainer, or **complete the exercises on your own** later – every exercise has a goal, time box, steps, a copy-ready prompt and what "good" looks like.

### Mapping to the official AB-6008 *Delegate work with AI* exercises

| Workshop block | Official exercise (Microsoft Learn) | Perfetti alternative |
|---|---|---|
| 5. Cowork | *Delegate your first task to Copilot Cowork* (15 min) | HR-C1 / FIN-C1 |
| 5. Cowork | *Draft your weekly manager update* (20 min) | HR-C1 / FIN-C3 |
| 5. Cowork | *Build your own Cowork skill* (20 min) | HR-C2 / FIN-C2 |

## Use-case coverage (from the PVM HR and Finance teams)

**Finance** – all five business cases are covered:

| # | PVM business case | Exercise(s) |
|---|---|---|
| 1 | State-wise Trial Balance for GST audit, from sanitised purchase records, reconciled for GST returns | FIN-A1, FIN-A2 |
| 2 | Scenario-based IDS computation (sales, purchases, stock-transfer pricing, RMPM cost, Capex refund from Apr-2027) | FIN-A3 |
| 3 | Extraction of purchase invoices from SharePoint / OneDrive using MIRO numbers | FIN-C4 |
| 4 | Monthly management letter – tables, graphs and comments updated automatically | FIN-D2, FIN-C1, FIN-C2 |
| 5 | IBP RR – demand/supply Excel to financial format per product family + PowerPoint update | FIN-D3, FIN-C3 |

**HR** – one or more exercises for every HR area:

| HR area | Exercise(s) |
|---|---|
| Talent Acquisition – JD, interview guide, recruitment dashboard, candidate communication | HR-D2, HR-D4, HR-A4 |
| HR Business Partnering – attrition, feedback synthesis, workforce planning | HR-A1, HR-A2 |
| Compensation & Benefits – salary analysis, benefits communication | HR-A3, HR-D4 |
| Learning & Development – content, calendar, assessments, feedback | HR-A5, HR-C2 |
| Employee Engagement – survey analysis, campaigns, recognition | HR-A2, HR-D3 |
| HR Operations – email tracking, policy FAQs, letters, process docs | HR-D5, HR-C2, HR-C3 |
| Performance Management – goal templates, competency frameworks, cycle comms | HR-D6 |
| HR Leadership – executive presentation, workforce insights, budget commentary | HR-D3, HR-C1 |

## Repository layout

```
Perfetti-Copilot-Workshop/
├── README.md                         ← you are here
├── 01-Copilot-Foundations.md         ← theory: intro + what to use when + prompting
├── labs/
│   ├── HR-Lab-Guide.md
│   ├── Finance-Lab-Guide.md
│   └── Bring-Your-Own-Use-Case.md
├── trainer/
│   └── Trainer-Run-of-Show.md        ← minute-by-minute script for the trainer
└── sample-data/
    ├── README.md                     ← data dictionary
    ├── HR/        (3 workbooks, 2 Word documents)
    └── Finance/   (6 workbooks, 1 Word letter, 1 PowerPoint deck, 8 invoice PDFs)
```

## Before you start (5 minutes)

1. Sign in to **https://m365.cloud.microsoft** (Microsoft 365 Copilot app) with the account you will use today.
2. Download this repository (**Code → Download ZIP**) and unzip it.
3. Upload the `sample-data` folder to **OneDrive → My files → Copilot-Workshop**. For FIN-C4, also upload the two invoice folders as they are – they simulate a SharePoint library and a OneDrive folder.
4. Check you can see **Researcher**, **Analyst** and **Cowork** in the Copilot app's agent list. If one is missing, tell the trainer – availability depends on your licence and your tenant settings.

## Golden rules for AI Ambassadors

- **You are the pilot.** Copilot drafts; you check numbers, tax positions and people decisions before anything leaves your hands.
- **Verify every figure** that goes into a GST return, an audit file, an IDS claim or a management letter against the source system.
- **Never ask Copilot to rate, rank or make decisions about named individuals** (hiring, performance, pay). Analyse at group level and keep people decisions with managers and HR.
- **Use approved tools only.** Copilot respects your existing permissions and sensitivity labels – it will not show you files you cannot already open.
- **Draft first, send later.** In Cowork, ask for drafts and approve sends yourself until you trust the workflow.
