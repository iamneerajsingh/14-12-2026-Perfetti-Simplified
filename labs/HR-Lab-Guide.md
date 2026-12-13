# HR track – hands-on lab guide
*Perfetti Van Melle India | Microsoft 365 Copilot workshop*

**Sample files** (folder `sample-data/HR` – upload to OneDrive → `Copilot-Workshop/HR`):

| File | What is in it |
|---|---|
| `PVM_HR_Employee_Master_Attrition_FY27.xlsx` | 320 employees, salary bands, 12 open requisitions |
| `PVM_HR_Engagement_Survey_Oct2026.xlsx` | 240 anonymous pulse-survey responses with comments |
| `PVM_HR_Training_Feedback_FY27.xlsx` | 180 feedback forms across 6 programmes |
| `PVM_HR_Leave_and_Hybrid_Work_Policy_SAMPLE.docx` | Sample leave, holiday and hybrid-work policy |
| `PVM_HR_Hiring_Notes_ASM_UP_East.docx` | Hiring manager's rough notes for an Area Sales Manager role |

> **How to attach a file to a prompt:** in Copilot Chat type `/` and pick the file, or use the **+ / paperclip** button. In Word, Excel and PowerPoint open the file first and then open Copilot.

> **Each hands-on block is 20 minutes.** Do the ⭐ exercise first, then pick any other one. Exercises marked 🏠 are good for after the session.

---

## Block 3 – Draft content (Researcher, Word, PowerPoint, Outlook)

### HR-D1 ⭐ Researcher – retention benchmark brief (Talent Acquisition / HR Leadership) – 8 min
**Goal:** a cited, one-page brief that HR leadership can use to discuss field-sales attrition.
1. Open the **Microsoft 365 Copilot app → Agents → Researcher**.
2. Paste the prompt, answer Researcher's clarifying questions, and let it run (2–5 minutes).
```
Research attrition and retention practices for field sales teams (Territory Sales Executives and Area Sales Managers) in Indian FMCG and confectionery companies over the last two years.
Cover: typical attrition ranges, top reasons people leave, the retention levers that worked (pay, incentives, career paths, recognition, travel load), and what leading FMCG companies do differently.
Output: a one-page brief for the HR leadership team of Perfetti Van Melle India with 5 key findings, 5 recommended actions, and citations for every number.
```
**What good looks like:** numbers with sources, clear actions, no unsourced statistics. **Check:** open two of the cited links.

### HR-D2 ⭐ Word – JD and interview guide from rough notes (Talent Acquisition) – 7 min
1. In Word, create a blank document → **Copilot → Draft with Copilot**.
2. Reference the notes file with `/PVM_HR_Hiring_Notes_ASM_UP_East`.
```
Using /PVM_HR_Hiring_Notes_ASM_UP_East, write a job description for an Area Sales Manager – Uttar Pradesh East at Perfetti Van Melle India.
Sections: About the role, Key responsibilities (8 bullets), KPIs, Must-have and Good-to-have experience, What we offer. Inclusive, gender-neutral language. Do not mention the salary budget.
```
3. Then ask Copilot in the same document:
```
Add an interview guide at the end: 8 competency-based questions (distributor management, claims, rural expansion, team leadership), what a strong answer sounds like, and a 1–5 scoring rubric for each competency.
```
**Check:** the salary budget is NOT in the JD; the language is inclusive.

### HR-D3 PowerPoint – HR leadership deck (HR Leadership / Engagement) – 7 min
1. In PowerPoint → **Copilot → Create a presentation from a file** → choose the Word brief from HR-D1 (or `PVM_HR_Engagement_Survey_Oct2026.xlsx` summary from HR-A2).
```
Create a 6-slide presentation for the PVM India HR Leadership meeting: title, key workforce insights, attrition hot-spots, engagement survey themes, 3 recommended actions with owners and timelines, and asks from leadership. Keep text short and use visuals.
```
2. Ask: `Add speaker notes to every slide` and `Rewrite slide 3 for a CFO audience`.

### HR-D4 Outlook – candidate and benefits communication (Talent Acquisition / C&B) – 5 min
1. Outlook → **New mail → Copilot → Draft**:
```
Draft a warm email inviting a candidate to a second-round interview for the Area Sales Manager – UP East role at our Lucknow office on 18 December 2026 at 11:00. Ask them to bring ID proof and their last 3 payslips, and to confirm by reply.
```
2. Use **Coaching by Copilot** to check tone. 3. Draft a second email announcing the hybrid-work policy to Gurugram HQ staff (attach the policy file and ask Copilot to summarise the 3 changes that matter most).

### HR-D5 Policy FAQ and employee letters (HR Operations) – 6 min
In Copilot Chat (Work mode):
```
Using /PVM_HR_Leave_and_Hybrid_Work_Policy_SAMPLE, create an employee FAQ with the 12 questions people ask most (leave carry-forward, encashment, sick-leave certificate, paternity leave, hybrid anchor days, plant eligibility). Quote the policy section for every answer. If the policy does not answer something, say "Not covered – check with HR Operations".
```
Then: `Write a leave-encashment confirmation letter template with placeholders for name, employee ID, days encashed and amount.`

### HR-D6 🏠 Performance management templates – 6 min
```
Create a goal-setting template for FY2027-28 for Territory Sales Executives with 5 SMART goals (secondary sales, numeric distribution, fill rate, new outlets, claims hygiene), weights that add up to 100%, and measures. Then draft a competency framework with 6 competencies and behaviours at 3 proficiency levels, and a short email announcing the performance-cycle timeline (goal setting by 31 Jan, mid-year review in July, year-end in March).
```

---

## Block 4 – Analyse data (Analyst agent and Copilot in Excel)

> **Analyst** reasons step by step and writes and runs code over the files you give it – ideal for "why" questions. **Copilot in Excel** works *in* the workbook – formulas, pivots, charts, formatting.

### HR-A1 ⭐ Analyst – attrition analysis (HR Business Partnering) – 10 min
1. Copilot app → **Agents → Analyst** → attach `PVM_HR_Employee_Master_Attrition_FY27.xlsx`.
```
This is our FY27 (Apr–Nov 2026) employee master. Calculate the attrition rate overall and by function, location, grade and tenure band (<1, 1-3, 3-5, 5+ years).
Compare the CTC of leavers vs stayers as a compa-ratio against the Salary_Bands sheet (CTC / band midpoint).
Show the top exit reasons for voluntary leavers. Identify the 3 biggest hot-spots and explain the likely drivers. Give me charts and a short summary I can paste into an email.
Analyse groups only – do not list or rank individual employees.
```
**What good looks like:** Kolkata and Lucknow regional sales offices stand out; Sales compa-ratio is the lowest of all functions. Ask a follow-up: `Show me the code you used for the compa-ratio` – this is how you check Analyst's working.

### HR-A2 ⭐ Analyst – engagement survey synthesis (Engagement / HRBP) – 10 min
Attach `PVM_HR_Engagement_Survey_Oct2026.xlsx` (the README sheet has the question text).
```
Analyse this pulse survey. 1) Average score per question and per location, with a heat map. 2) Calculate eNPS (promoters 9-10 minus detractors 0-6). 3) Group the comments into themes, count them and give 2 representative quotes per theme. 4) Suggest 3 engagement campaign ideas that target the weakest areas, including one recognition idea for plant and support teams.
```
**What good looks like:** "My pay is fair" (Q4) and "career path" (Q3) are the lowest; Kolkata and Lucknow regional offices and Rudrapur plant have the lowest averages.

### HR-A3 Copilot in Excel – compa-ratio (Compensation & Benefits) – 8 min
Open `PVM_HR_Employee_Master_Attrition_FY27.xlsx` in Excel for the web → **Copilot**.
```
Add a column Band_Mid to Employee_Master that looks up Mid_CTC_INR from Salary_Bands by Grade, then a column Compa_Ratio = Annual_CTC_INR / Band_Mid formatted as a percentage.
```
```
Create a PivotTable of average Compa_Ratio by Function and Grade, and highlight cells below 90% in red.
```

### HR-A4 Copilot in Excel – recruitment dashboard (Talent Acquisition) – 7 min
On the **Open_Positions** sheet:
```
Build a recruitment dashboard on a new sheet: count of open roles by Stage, average Days_Open by Function, a funnel of Applications → Shortlisted → Interviews_Done by role, and flag requisitions open more than 90 days.
```

### HR-A5 🏠 Analyst – training feedback and L&D calendar – 8 min
Attach `PVM_HR_Training_Feedback_FY27.xlsx`:
```
Rank the programmes by average content, trainer and relevance rating, summarise the comments per programme, and recommend changes. Then propose a Q1 2027 learning calendar (January–March) for plants, sales and HQ, avoiding month-end weeks, and write 5 multiple-choice assessment questions for the Excel for Managers programme.
```

---

## Block 5 – Automate with Copilot Cowork

> **Cowork** turns an outcome into a plan, works across Outlook, Teams, Word, Excel and PowerPoint, and hands back finished files. It asks before it sends, posts or schedules anything. **Ask for drafts first.**

### HR-C1 ⭐ Delegate a multi-step deliverable (HR Leadership) – 10 min
*(Matches AB-6008 "Delegate your first task" and "Draft your weekly manager update".)*
Open **Cowork** and give it both HR workbooks (upload them, or point to your OneDrive folder):
```
I am preparing the monthly HR leadership pack for Perfetti Van Melle India.
Using PVM_HR_Employee_Master_Attrition_FY27.xlsx and PVM_HR_Engagement_Survey_Oct2026.xlsx:
1. Create a Word document "HR Monthly Insights – Nov 2026" with headcount, attrition by function and location, top exit reasons, engagement scores and eNPS, and 3 recommended actions.
2. Create a 5-slide PowerPoint summary of the same insights.
3. Draft (do NOT send) an email to the HR Head with a 5-line summary and both files attached.
Analyse groups only – no individual names. Show me the plan before you start.
```
**Watch for:** the plan Cowork proposes, the files it creates, and the approval card before any email.

### HR-C2 ⭐ Build a reusable Cowork skill (HR Operations / L&D) – 10 min
*(Matches AB-6008 "Build your own Cowork skill".)*
```
Create a Cowork skill called "PVM employee letter writer".
When I ask for an employee letter (confirmation, leave-encashment, experience letter, transfer letter or training nomination), the skill should:
- ask me for the employee name, ID, effective date and any amount;
- use PVM_HR_Leave_and_Hybrid_Work_Policy_SAMPLE.docx for policy facts and quote the section it relied on;
- produce a Word letter on a simple PVM letterhead with a reference number PVM/HR/<type>/<YYYY>/<sequence>;
- never invent policy terms – if something is not in the policy, leave a [CONFIRM WITH HR] placeholder.
```
Test it: `Write a leave-encashment letter for Riya Kapoor, PVM10234, 12 days, effective 31 March 2027.`

### HR-C3 🏠 Schedule it – weekly HR helpdesk tracker (HR Operations – email tracking) – 5 min
```
Every Monday at 09:00, look at the emails I received in the last 7 days whose subject contains "Leave", "Payslip", "Letter" or "Policy". Add one row per query to an Excel tracker "HR Helpdesk Tracker" (date, sender, category, summary, status = Open) and send me a 5-line summary in Teams of what is still open from last week. Do not reply to anyone.
```
**Discuss:** what must a human still review? (Answers to employees, anything about pay.)
