# Employee Delivery Monitoring Agent

## Updated for the 3 December 2026 task export
This version detects the task table header below the report metadata automatically. It reads `Started`, `Completed`, `Time Taken`, `Status`, `Employee`, `Title`, `Customer` and task address/check-in fields.

## What it provides
- Management dashboard: delivery counts, completed vs not completed, possible double punches, unmatched records, and master-list completion.
- Employee-wise page: each task with start time, end time, duration, customer, status, master-match result and duplicate flag. It also lists each employee's master-list assignments not found in the daily report, including employees with no daily punches.
- Daily, monthly and all-date views.
- Excel report with delivery log, master reconciliation, duplicate review and employee summary.
- CSV export for each employee.
- Optional employee mapping CSV if names differ between daily report and master list.

## Matching logic
1. Employee + task ID (`Title`) exact match.
2. If task ID is not an exact match, employee + customer name is used as a fallback.
3. Repeated same employee + customer on the same date, or repeated employee + task ID, is marked **Possible Double Punch** for manual review.

## Run on Windows
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```
Upload the daily report and Master List from the sidebar.

## Note
Duplicate flags are alerts for verification, not proof of misconduct. The master list remains the source of assigned tasks; unmatched records should be checked rather than silently counted as delivered.


## Data Accuracy
The app reads the existing `Accuracy %` column from the daily Excel report. It preserves the original source values and does not calculate or overwrite them. It displays each delivery's recorded accuracy, the overall average on the management dashboard, and the selected employee's average on the employee-wise page. Blank or non-numeric values display as N/A and are excluded from averages. Employee-wise PDF and Excel exports include the accuracy information.


## Master-list completion percentages
The management dashboard calculates delivered and not-found percentages against the total number of master-list assignments (not against the number of daily punch records). It shows the overall completion percentage and a progress bar. Missing assignments are sorted to the top of the reconciliation table.
\n\nThe Delivery Status pie chart uses master-list assignments as its denominator and displays Delivered vs Not found percentages. It does not use daily punch counts.\n

## Delivery duration flags
- Under 20 seconds: yellow warning.
- Over 7 minutes (more than 420 seconds): red warning.
- From 20 seconds through exactly 7 minutes: normal.
- Missing or invalid duration: N/A.
The duration flag is shown in the employee-wise delivery history, duplicate-punch review and employee PDF. Dashboard counters summarize short and long durations. The original duration value is not changed.


## Employee-wise management summary table
The main dashboard includes a consolidated employee table with master assignments, delivered tasks, tasks not found in the daily report, daily delivery records, completed punches, possible double punches, under-20-second and over-7-minute duration flags, and average delivery duration. The table includes employees found in either the master list or the daily task file and can be downloaded as CSV.


## Employee daily start/end times in dashboard summary
The employee-wise management summary now includes:
- First Task Start Time: earliest `Started` timestamp for that employee in the selected reporting period.
- Last Task End Time: latest `Completed` timestamp for that employee in the selected reporting period.
For Daily view these are the first and last times on the selected date. For Monthly view they span the selected month. For All dates they span the entire uploaded report. Employees with no delivery records show N/A.
