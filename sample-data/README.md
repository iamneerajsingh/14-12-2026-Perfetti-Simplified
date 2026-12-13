# Sample data dictionary
All files are **fictitious** and created for training. Brand names are used only as product-family labels. GSTINs use the fake PAN `AAACP0000P` (company) or random letters (vendors).

## HR
| File | Sheets | Key columns |
|---|---|---|
| PVM_HR_Employee_Master_Attrition_FY27.xlsx | Employee_Master, Salary_Bands, Open_Positions | Function, Location, Grade, Date_of_Joining, Annual_CTC_INR, Engagement_Score_1to5, Status, Exit_Date, Exit_Type, Exit_Reason |
| PVM_HR_Engagement_Survey_Oct2026.xlsx | Survey_Responses | Function, Location, Tenure_Band, Q1–Q8 (1–5), eNPS_0to10, Comment |
| PVM_HR_Training_Feedback_FY27.xlsx | Training_Feedback | Programme, Session_Date, Venue, Content/Trainer/Relevance ratings, Comment |
| PVM_HR_Leave_and_Hybrid_Work_Policy_SAMPLE.docx | – | 8 policy sections |
| PVM_HR_Hiring_Notes_ASM_UP_East.docx | – | Hiring manager notes for REQ-27-101 |

## Finance
| File | Sheets | Key columns |
|---|---|---|
| PVM_FIN_Purchase_Register_MIRO_FY27.xlsx | Purchase_Register, Plant_Master, GSTR2B_Summary, Answer_Key (hidden) | MIRO_Doc_No, Plant_Code, Plant_State, Plant_GSTIN, Vendor_GSTIN, HSN_SAC, Taxable_Value_INR, IGST/CGST/SGST, ITC_Eligible |
| PVM_FIN_GL_Balances_by_State_Nov2026.xlsx | GL_Balances | Business_Place, State, GSTIN, GL_Account, Debit, Credit, Net_Balance |
| PVM_FIN_IDS_Scenario_Model_FY27.xlsx | Base_Data, Drivers, Computation (live formulas, scenario picker in B2), Scenario_Summary (+chart) | Sales, stock transfer, RMPM, capex; scenario drivers |
| PVM_FIN_MIRO_List_for_IDS_Actualisation.xlsx | MIRO_List | MIRO_Doc_No, Register_Taxable_Value_INR, columns to fill |
| Invoices/… (8 PDFs) | – | Supplier, GSTIN, invoice no/date, taxable value, tax, total, MIRO stamp |
| PVM_FIN_MIS_Pack_FY27_Nov2026.xlsx | PnL_by_Family, Opex, Working_Capital | Month, Product_Family, Scenario (Actual/Budget/Last Year), Net_Sales, Gross_Margin, Contribution (INR Cr) |
| PVM_FIN_Management_Letter_Oct2026.docx | – | Previous month's letter: headlines, tables, chart, commentary |
| PVM_FIN_IBP_Demand_Supply_Dec2026.xlsx | Demand_Plan, Supply_Plan, Price_Cost_per_Tonne, Financial_Format (empty) | Tonnes by family and month Jan–Jun 2027 |
| PVM_FIN_IBP_RR_Deck_Nov2026.pptx | 5 slides | Previous IBP RR deck |
