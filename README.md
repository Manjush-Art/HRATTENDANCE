# HR DataCheck — RMG Attendance Audit MVP v0.5

## What this MVP does

- Imports attendance data from `.xlsx`, `.xls`, or `.csv` files.
- Lets HR map the source columns to Employee ID, Date, Status, In Time, Out Time, and Shift.
- Optionally imports an employee master and flags IDs that do not match or are duplicated in the master.
- Checks missing required fields, invalid dates, duplicate employee/date records, unknown statuses, missing or malformed punches, late arrival, and early departure when the shift end is configured.
- Applies configurable RMG leave codes and produces a provisional leave-usage ledger.
- Exports a full audit, exceptions, and leave ledger as CSV.
- Includes synthetic demo records and downloadable CSV templates.

## Important limits

This is a **private-pilot MVP**, not a production HRIS or payroll system. It does not calculate wages, overtime pay, statutory benefits, final leave entitlement, or disciplinary outcomes. Results are prompts for HR verification, not automatic decisions. The Shift T and T1 end times are intentionally blank until the factory confirms them. Confirm each factory's policies and applicable legal requirements before use.

The app processes imported files in the user's browser. The app does not send employee file contents to Netlify or to an application backend. The Excel reader is loaded from the SheetJS CDN; CSV import does not require that library. Do not publish real employee data in the demo or use it without the employer's authorization.

## Local test

1. Open `index.html` in a current desktop browser while connected to the internet (Excel import needs the SheetJS CDN).
2. Select **Load demo data**.
3. Click **Run data-quality audit**.
4. Try the filters and export buttons.
5. For CSV-only testing, the demo data can also be opened as files using the upload controls.

## Deploy to Netlify

This is a static site; there is no build step and no database.

1. Extract this ZIP into a folder.
2. Sign in to the correct Netlify team, then open [Netlify Drop](https://app.netlify.com/drop).
3. Drag the extracted `HR_DataCheck_MVP_v0.5` folder containing `index.html`, `app.js`, and `netlify.toml` into the deploy area (not the ZIP file itself).
4. Because `netlify.toml` sets `publish = "."`, no build command is needed.
5. After deployment, open the site URL and run the demo before considering any private pilot.

For a Git-based deployment, commit all files at the project root and let Netlify use the included configuration.

## Suggested pilot boundary

Start with synthetic data. For the first real pilot, use one consenting factory, one HR-authorized user, a copy of a non-production export, and a written agreement about data handling. Ask the factory to verify the shift schedule, attendance codes, leave codes, and exception examples before interpreting the report.
