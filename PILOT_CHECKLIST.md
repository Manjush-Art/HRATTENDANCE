# HR DataCheck — first pilot checklist

1. Open the deployed site and click **Load demo data**.
2. Click **Run data-quality audit**. Confirm that 9 records and 7 unique employee IDs are shown.
3. Confirm the sample highlights a duplicate employee/date entry, late/early exceptions, zero punch times, and one unmatched employee ID.
4. Select the **Error**, **Review**, and **Info** filters to check the exception table.
5. Export the exceptions CSV and open it in Excel.
6. Download both CSV templates. Replace the sample records with synthetic test records and import them again.
7. Test `.xlsx` import separately in the deployed browser while connected to the internet.
8. Confirm Shift A, T and T1 start/end times, grace period, status codes, leave codes and leave allocations with the factory before a private pilot.
9. Use actual employee data only with employer authorization and after agreeing who can access the site and how files will be handled.

## Acceptance boundary

A pilot passes only when HR can import its export without losing rows, the mapped columns are correct, each exception is explainable, and exported results reconcile to the source records. The MVP does not calculate payroll or make legal/disciplinary decisions.
