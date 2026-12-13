# Finance track – hands-on lab guide
*Perfetti Van Melle India | Microsoft 365 Copilot workshop*

**Sample files** (folder `sample-data/Finance` – upload to OneDrive → `Copilot-Workshop/Finance`):

| File | What is in it | Business case |
|---|---|---|
| `PVM_FIN_Purchase_Register_MIRO_FY27.xlsx` | ~730 MIRO lines, Apr–Nov 2026, 6 GSTINs – **intentionally dirty** – plus Plant_Master and GSTR2B_Summary | 1, 3 |
| `PVM_FIN_GL_Balances_by_State_Nov2026.xlsx` | YTD GL balances per business place (GSTIN) | 1 |
| `PVM_FIN_IDS_Scenario_Model_FY27.xlsx` | Base data, scenario drivers, live computation, scenario summary (**illustrative IDS logic**) | 2 |
| `PVM_FIN_MIRO_List_for_IDS_Actualisation.xlsx` | 10 MIRO numbers to find invoices for | 3 |
| `Invoices/SharePoint_Manesar_AP_Invoices/` and `Invoices/OneDrive_Rudrapur_AP_Invoices/` | 8 sample supplier invoices (PDF) with the MIRO number stamped on them | 3 |
| `PVM_FIN_MIS_Pack_FY27_Nov2026.xlsx` | P&L by product family (Actual / Budget / LY), Opex, working capital | 4 |
| `PVM_FIN_Management_Letter_Oct2026.docx` | Last month's management letter – the format to follow | 4 |
| `PVM_FIN_IBP_Demand_Supply_Dec2026.xlsx` | Demand plan, supply plan, price-cost per tonne, empty Financial_Format sheet | 5 |
| `PVM_FIN_IBP_RR_Deck_Nov2026.pptx` | Last cycle's IBP RR deck | 5 |

> ⚠️ **About IDS:** the workbook models IDS as "a reimbursement % of net GST paid in cash by the eligible unit, capped at a % of eligible capex". This is a **training simplification** – replace the logic with PVM's actual method before relying on any number.

> **Each hands-on block is 20 minutes.** Do the ⭐ exercise first, then pick another. 🏠 = good for after the session.

---

## Block 3 – Draft content (Researcher, Word, PowerPoint, Outlook)

### FIN-D1 ⭐ Researcher – GST audit readiness brief – 8 min
Copilot app → **Agents → Researcher**:
```
Prepare a GST audit-readiness brief for the finance team of an FMCG manufacturer in India with plants in Haryana and Uttarakhand and depots in four other states.
Cover: what GST auditors typically ask for (state-wise trial balance, ITC reconciliation with GSTR-2B, stock-transfer valuation between GSTINs, capital-goods ITC), the most common audit observations, and recent changes to ITC rules and GSTR-2B / 3B that affect monthly reconciliation.
Output: a 1-page checklist plus a table "Document – Why the auditor needs it – Where it comes from in SAP". Cite official sources (CBIC, GST Council) for every rule.
```
**Check:** every rule has an official source; ask a follow-up if a citation is a blog rather than CBIC.

### FIN-D2 ⭐ Word – draft the November management letter commentary – 7 min
1. Open `PVM_FIN_Management_Letter_Oct2026.docx` → **File → Save a copy** as `Management_Letter_Nov2026.docx`.
2. Open Copilot in Word:
```
Update this letter for November 2026 using /PVM_FIN_MIS_Pack_FY27_Nov2026.
Keep the same headings and table layout. Refresh the headlines, key-figures table (Actual, Budget, Var vs Bud, LY, Var vs LY) and the product-family table with November numbers (INR Cr, one decimal).
Rewrite the commentary: sales, margin, costs and working capital, explaining the 2 biggest positive and 2 biggest negative variances vs budget.
Mark any sentence you could not support from the MIS pack with [CHECK].
```
**What good looks like:** Nov net sales ≈ INR 379.4 Cr vs budget 378.0 Cr; Center Fresh ≈ +8% vs budget; Alpenliebe ≈ −5% with lower margin. **Always tick back the numbers to the MIS pack.**

### FIN-D3 PowerPoint – IBP RR deck refresh – 7 min
1. Open `PVM_FIN_IBP_RR_Deck_Nov2026.pptx` → save a copy as `IBP_RR_Deck_Dec2026.pptx`.
2. Copilot in PowerPoint:
```
Update this deck for the December 2026 IBP cycle (horizon Jan–Jun 2027) using /PVM_FIN_IBP_Demand_Supply_Dec2026. Refresh the volume summary and the financial summary tables by product family, update the risks and opportunities based on where consensus demand exceeds capacity or inventory falls low, and add speaker notes.
```
*(Tip: do FIN-C3 first if you want Cowork to calculate the financials for you.)*

### FIN-D4 Outlook – reply to the GST auditor / BU heads – 5 min
1. Write yourself a test email: *"Please share the state-wise TB for Uttarakhand and Haryana for Apr–Nov 2026 and explain the ITC difference with GSTR-2B for P05."*
2. Open it → **Copilot → Draft a reply**:
```
Reply professionally: confirm we will share the state-wise TBs by 18 December, explain that the ITC difference is being reconciled invoice by invoice, and list the 3 documents we will attach. Keep it under 120 words.
```
3. Summarise a long thread with **Summarize by Copilot** and ask *"What are the open action items and who owns them?"*

---

## Block 4 – Analyse data (Analyst agent and Copilot in Excel)

### FIN-A1 ⭐ Analyst – sanitise the purchase register and build state-wise purchases (Business case 1) – 10 min
Copilot app → **Agents → Analyst** → attach `PVM_FIN_Purchase_Register_MIRO_FY27.xlsx`.
```
This is our MIRO purchase register for Apr–Nov 2026 (sheet Purchase_Register) with a Plant_Master sheet.
Step 1 – Data quality: find and list duplicates (same MIRO_Doc_No and values), state names that are inconsistent or blank (fix them from Plant_Master using Plant_Code), vendor GSTINs that are not 15 characters, IGST charged where vendor state = plant state, and invoices where total ≠ taxable value + IGST + CGST + SGST. Give me a table of every issue with the MIRO number.
Step 2 – Produce a clean register (duplicates removed, states fixed) as a downloadable Excel file with an "Issues_Log" sheet.
Step 3 – From the clean data, build a state-wise (GSTIN-wise) summary by month: taxable value, IGST, CGST, SGST, ITC-eligible tax.
Explain each step and show the code.
```
**What good looks like:** 12 duplicates, 15 state-name problems (9 inconsistent + 6 blank), 4 short GSTINs, 4 total mismatches and at least 1 wrong tax type. Ask: `Which of these issues would a GST auditor care about most, and why?`

### FIN-A2 ⭐ Analyst – state-wise Trial Balance and GSTR-2B reconciliation (Business case 1) – 10 min
Attach the clean register from FIN-A1 (or the original), plus `PVM_FIN_GL_Balances_by_State_Nov2026.xlsx`.
```
1) Build a state-wise Trial Balance from GL_Balances: one column per business place (state / GSTIN), rows = GL accounts, debit and credit, and prove each state's TB balances to zero.
2) Reconcile ITC: compare ITC-eligible IGST/CGST/SGST in the purchase register with GSTR2B_Summary by GSTIN and fiscal period. Show differences above INR 10,000, and the % difference.
3) Write a short note for the GST auditor explaining the reconciliation approach and the open differences.
Output an Excel file with sheets State_TB, ITC_Recon and Audit_Note.
```
**Talking point:** the Branch/HO inter-unit account is what makes each state's TB balance – auditors always ask about it.

### FIN-A3 ⭐ Copilot in Excel – IDS scenario modelling (Business case 2) – 10 min
Open `PVM_FIN_IDS_Scenario_Model_FY27.xlsx` in Excel → **Copilot**. Read the README sheet first.
1. Understand the model:
```
Explain how the IDS incentive on the Computation sheet is calculated, step by step, and which drivers on the Drivers sheet affect it most.
```
2. Add a scenario:
```
Add a new scenario row on Drivers called "Q4 sugar +12% and Sales +5%" with Sales_Change 5%, Purchase_Change 3%, RMPM_Cost_Change 12%, other values as Base case, and extend Scenario_Summary and the chart to include it.
```
3. Sensitivity:
```
On a new sheet, build a sensitivity table of IDS_Incentive_FY27 for Sales_Change from -10% to +10% (steps of 5%) against RMPM_Cost_Change from 0% to 12% (steps of 4%), using the Base case for everything else.
```
4. Narrative: switch to **Analyst** or Copilot Chat and ask for *"a 120-word note for the CFO comparing the scenarios, including when the capex cap starts to bind and the FY28 impact of the Capex refund effective April 2027."*

**What good looks like:** Base ≈ INR 19.4 Cr; Sales +10% hits the capex cap (≈ INR 21.1 Cr); downside combined ≈ INR 17.0 Cr; Capex refund adds ≈ INR 9.6 Cr in FY28.

### FIN-A4 🏠 Copilot in Excel – MIS variance analysis (Business case 4) – 8 min
Open `PVM_FIN_MIS_Pack_FY27_Nov2026.xlsx`:
```
Create a PivotTable of Net_Sales and Gross_Margin for Nov-26 by Product_Family and Scenario, add columns for variance vs Budget and vs Last Year (value and %), and a clustered column chart of Actual vs Budget net sales by family.
```
```
Which product families drove the gross-margin variance vs budget in November? Split it into volume/price effect and margin-rate effect.
```

---

## Block 5 – Automate with Copilot Cowork

### FIN-C1 ⭐ Delegate the November management letter end-to-end (Business case 4) – 10 min
*(Matches AB-6008 "Delegate your first task" / "Draft your weekly manager update".)*
Open **Cowork** and upload (or point to) the MIS pack and the October letter:
```
Prepare the Perfetti Van Melle India management letter for November 2026.
Inputs: PVM_FIN_MIS_Pack_FY27_Nov2026.xlsx (numbers) and PVM_FIN_Management_Letter_Oct2026.docx (format to follow).
1. Create "Management_Letter_Nov2026.docx" in exactly the same structure: headlines, key-figures table, product-family table, a bar chart of Actual vs Budget net sales by family, commentary, working capital, outlook and actions.
2. All values in INR crore with one decimal; variances vs Budget and Last Year.
3. Add a final sheet-style appendix "Numbers check" listing every figure in the letter and the sheet/cell it came from.
4. Draft (do NOT send) an email to the BU Finance Director with the letter attached and a 4-line summary.
Show me your plan first.
```

### FIN-C2 ⭐ Turn it into a monthly skill and schedule (Business case 4) – 7 min
*(Matches AB-6008 "Build your own Cowork skill".)*
```
Save what we just did as a Cowork skill called "PVM monthly management letter".
Inputs each month: the latest MIS pack in my OneDrive folder Copilot-Workshop/Finance and the previous month's letter.
Rules: keep the letter structure identical, INR crore with one decimal, explain the top 2 positive and top 2 negative variances, mark unsupported statements with [CHECK], always add the "Numbers check" appendix, never send – only draft the email.
```
Then:
```
Run the "PVM monthly management letter" skill on working day 5 of every month at 10:00 and notify me in Teams when the draft is ready.
```

### FIN-C3 IBP RR – Excel to financial format and PowerPoint (Business case 5) – 8 min
```
Using PVM_FIN_IBP_Demand_Supply_Dec2026.xlsx:
1. Fill the Financial_Format sheet for every product family and month (Jan–Jun 2027): Volume (T) = Consensus_Demand_T, Net sales = volume × NSR per tonne, RMPM and conversion cost = volume × cost per tonne, Gross margin and GM %, in INR crore, with H1 totals. Use formulas, not pasted values.
2. Flag months where Consensus_Demand_T exceeds Capacity_T or Closing_Inventory_T is below 2 weeks of demand.
3. Update PVM_FIN_IBP_RR_Deck_Nov2026.pptx into "IBP_RR_Deck_Dec2026.pptx" with the new volume and financial tables and refreshed risks and opportunities.
```

### FIN-C4 🏠 Find and extract purchase invoices by MIRO number (Business case 3) – 10 min
Upload the two invoice folders exactly as they are to OneDrive (or use a SharePoint library):
```
For every MIRO number in PVM_FIN_MIRO_List_for_IDS_Actualisation.xlsx, find the supplier invoice in my folders Invoices/SharePoint_Manesar_AP_Invoices and Invoices/OneDrive_Rudrapur_AP_Invoices. The MIRO number is either in the file name or stamped on the invoice ("AP stamp - MIRO Doc").
Extract supplier name, supplier GSTIN, invoice number, invoice date, taxable value, IGST/CGST/SGST and total.
Fill the MIRO_List sheet (Invoice_Found, Invoice_File, Invoice_Taxable_Value_INR, Difference_INR vs the register, Remarks) and list exceptions: MIRO numbers with no invoice and invoices whose value differs from the register.
```
**What good looks like:** 8 invoices found, 2 MIRO numbers with no invoice, and 1 invoice that is INR 2,500 higher than the register.
**Production note:** for thousands of invoices across many libraries, plan a Copilot Studio agent or a Power Automate + AI Builder flow – discuss with IT.
