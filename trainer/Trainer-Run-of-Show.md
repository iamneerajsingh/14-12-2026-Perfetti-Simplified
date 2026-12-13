# Trainer run-of-show – PVM India Copilot workshop (HR + Finance)
**Date:** Mon 14 Dec 2026 · **Time:** 13:00–16:00 IST · **Format:** in-person · **Audience:** PVM Finance and HR AI Ambassadors
**Requested agenda:** Intro (15) · What to use when (10) · Drafting (45) · Analysis (45) · Cowork (45)

## Before the room opens (30 min before)
- [ ] Upload `sample-data` to your demo OneDrive (`Copilot-Workshop/HR`, `Copilot-Workshop/Finance`, invoice folders as-is).
- [ ] Pre-run the long jobs once (**Researcher FIN-D1** and **Cowork FIN-C1**) so you have a finished output to fall back on if Wi-Fi is slow.
- [ ] Check Researcher, Analyst and Cowork are visible for a **learner-equivalent** account. ⚠️ A demo that works in the trainer tenant can fail for learners – licences, agent availability and Cowork enablement are set per tenant.
- [ ] Confirm whether learners use their **own PVM tenant** (real Premium licences) or the **Skillable lab** (AB-6008). In the lab tenant, use sample data only.
- [ ] Put the GitHub link on a QR code on the first slide.
- [ ] Hide the `Answer_Key` sheet in the purchase register (already hidden) – reveal it during the debrief.

## Minute-by-minute

| Time | Block | Trainer does | Learners do |
|---|---|---|---|
| 13:00 | Welcome | Who's in the room (hands up: HR / Finance). Finance leadership's goal: *let Copilot update the management letter tables and draft the comments*. Promise: you'll see that today. | Open m365.cloud.microsoft, download the repo |
| 13:05 | **1. Intro to Copilot** | 3 ideas: grounding, permissions, you're in control. Chat vs apps vs agents diagram. Live demo: summarise the AI-Ambassadors mail thread (Work vs Web). GCSE prompt formula. | Watch, try one prompt |
| 13:15 | **2. What to use when** | Decision table → 5-question decision game (in `01-Copilot-Foundations.md`). | Shout answers |
| 13:25 | **3. Drafting – theory (10)** | Researcher = deep, cited, minutes not seconds. Word/PPT/Outlook = in the flow. Show "reference a file with /". | |
| 13:35 | **Demo (10)** | Finance: FIN-D2 update Oct letter → Nov (the "wow" for Finance leadership). HR: HR-D2 JD from rough notes. Kick off Researcher FIN-D1 in the background and come back to it. | Watch |
| 13:45 | **Hands-on (20)** | Walk the room. HR ⭐ HR-D1 + HR-D2; Finance ⭐ FIN-D1 + FIN-D2. | Lab guides |
| 14:05 | **Share-out (5)** | 2 volunteers: one HR, one Finance. Ask "what did you have to correct?" | |
| 14:10 | **4. Analysis – theory (10)** | Analyst = reasoning + Python over raw files, shows its code; Copilot in Excel = changes the workbook. Data must be clean tables with headers. | |
| 14:20 | **Demo (10)** | Finance: FIN-A1 dirty register → issues list → state-wise summary. Show the code. HR: 2 min of HR-A1 attrition hot-spots. | Watch |
| 14:30 | **Hands-on (20)** | HR ⭐ HR-A1, HR-A2. Finance ⭐ FIN-A1/FIN-A2 or FIN-A3 (IDS). | Lab guides |
| 14:50 | **Share-out (5)** | Reveal the answer key – how many issues did Analyst catch? | |
| 14:55 | Break | Kick off Cowork FIN-C1 so the result is ready after the break. | |
| 15:05 | **5. Cowork – theory (10)** | Chat answers, Cowork *does*: plan → act across apps → hand back files → asks before sending. Skills = reusable instructions; scheduled tasks = runs on its own. Guardrails: draft first, approve sends, review outputs. Cowork vs Copilot Studio (team-wide agents later). | |
| 15:15 | **Demo (10)** | Show FIN-C1 result → save as skill (FIN-C2) → schedule for working day 5. Mention IBP RR (FIN-C3) and MIRO invoices (FIN-C4) as next candidates. | Watch |
| 15:25 | **Hands-on (20)** | HR ⭐ HR-C1, HR-C2. Finance ⭐ FIN-C1, FIN-C2. Lab-tenant learners: AB-6008 *Delegate your first task* (15) or *Build your own Cowork skill* (20). BYO: `Bring-Your-Own-Use-Case.md`. | |
| 15:45 | **Share-out (5)** | One skill per team. | |
| 15:50 | **Wrap-up (10)** | AI Ambassador homework (below). Feedback. Q&A. | |

**If you are running late:** cut the share-outs to 2 min and move 🏠 exercises to homework. **If Cowork is not available for learners:** demo it yourself and let learners do the same flow step-by-step with Copilot in Word + Excel.

## Answer key (sample data)

**HR**
| Check | Expected result |
|---|---|
| Headcount / leavers (Apr–Nov) | 320 employees, 52 exits → about 16% YTD attrition |
| Hot-spots | Kolkata Regional Office 58%, Lucknow Regional Office 29%, Manesar Plant 21% |
| Function | Sales highest (26%); Sales has the lowest average compa-ratio (~0.96) |
| Top voluntary exit reasons | Career growth, better compensation outside, manager relationship |
| Survey lowest items | Q4 "My pay is fair" (2.96), Q3 career path (3.30), Q6 leadership communication (3.30) |
| Lowest locations (survey) | Kolkata RO, Lucknow RO, Rudrapur Plant · eNPS ≈ −28 |
| Training | "Excel for Managers" lowest rated; "AI Ambassador Bootcamp" highest |
| Oldest open requisition | REQ-27-105 Territory Sales Executive (137 days) |

**Finance**
| Check | Expected result |
|---|---|
| Injected register issues | 12 duplicates, 9 inconsistent state names, 6 blank states, 4 short GSTINs, 4 total mismatches, 1 IGST on intra-state |
| Largest purchase states | Haryana (Manesar) and Uttarakhand (Rudrapur) |
| State TB | Every business place nets to zero through GL 290100 Branch/HO inter-unit |
| GSTR-2B | Some GSTIN-periods are 1.5–3% lower in 2B than in books – these are the recon differences |
| IDS FY27 (INR Cr) | Base 19.4 · Sales +10% 21.1 (cap binds) · RMPM +8% 18.6 · ST price −5% 18.9 · Downside 17.0 · FY28 Capex refund +9.6 |
| Nov MIS (INR Cr) | Net sales 379.4 vs Bud 378.0 vs LY 347.5 · GM 189.4 vs 191.0 · Center Fresh 110.8 vs 102.6 · Alpenliebe 82.1 vs 86.4 |
| MIRO invoices | 8 found; 5105614733 and 5105614932 missing; 5105611969 invoice is INR 2,500 above the register |

## Likely questions
| Question | Short answer |
|---|---|
| Is our data used to train the model? | No. Microsoft 365 Copilot doesn't use your prompts, responses or Microsoft Graph data to train the foundation models, and it respects your existing permissions and labels. |
| Can Copilot file our GST return? | No – it prepares, reconciles and explains. Filing and sign-off stay with Finance. |
| Can it read SAP directly? | Not out of the box in Copilot Chat. Export to Excel today. Connectors or Copilot Studio can bring in ERP data later – talk to IT. |
| Can Cowork send mails on its own? | It asks for approval before sending. Keep "draft only" in prompts until you trust the workflow. |
| How accurate is Analyst? | It shows its code and steps – check them. Treat it like a smart analyst on day one: review the work. |
| Cowork vs Copilot Studio? | Cowork = delegate your own work, today. Studio = build a governed agent for a whole team (e.g. a GST helpdesk agent). |

## AI Ambassador homework (wrap-up slide)
1. Finish one ⭐ exercise you did not get to.
2. Pick **one** real monthly task, run it with Copilot twice, and note the time saved.
3. Bring it to the first 2027 AI agenda meeting   – as a candidate skill or Copilot Studio agent.
