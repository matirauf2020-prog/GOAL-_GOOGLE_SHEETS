# Scholarship Tracker setup

The repository now includes a standalone scholarship tracker at `scholarships.html`. Open it from the deployed site at `/scholarships.html`.

## Import the provided scholarship backup

1. Open the deployed site over HTTPS and visit `scholarships.html`.
2. Select **Import JSON** and choose `scholarships-backup-2027-28-complete.json` (or any JSON backup with an `entries` array).
3. Choose merge or replace. Export a JSON backup before replacing a list you need to keep.
4. Review the deadlines and requirements on each card; verify them against each programme's official website before applying.

## Save to Google Sheets

1. Open **Google Sheets & backup** and select **Connect Google**. Use the same public OAuth web client configured by this site. Google Sheets API must be enabled and the site's HTTPS origin authorized in Google Cloud.
2. Select **Create private scholarship sheet** to create a dedicated spreadsheet in your Google account, or paste the URL of an existing scholarship sheet and select **Use this Sheet**.
3. The app creates a `Scholarships` tab. Every record is stored as its full JSON record in the tab's `Record JSON` column, with name and university in separate readable columns.
4. Click **Save all data to Sheet** and wait for the **Saved to Google Sheets** message. Connected edits are also uploaded automatically after a short delay. Reconnect Google if authorization expires.

The sheet is created in the signed-in account and is private by default. Keep its Google sharing setting restricted. This tracker uses its own spreadsheet selection and local browser storage; it does not modify the separate GoalOS workspace spreadsheet. Local edits made while disconnected are not in the cloud until a successful save. Keep an exported JSON backup as well.
