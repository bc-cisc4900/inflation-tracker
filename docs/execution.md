# Execution Instructions

## Website
Open the public website or visit GitHub Pages. The root-level `index.html` is the current public website and retrieves live price data from the Render-hosted backend.

## Grocery Importer
1. Navigate into the `grocery-importer/` folder.
2. Run the importer or server files as needed using Node.js.
3. Use sample grocery data files or spreadsheet exports as input if applicable.

## Database
1. Sign into the existing Supabase project with authorized access and open the SQL Editor. 
2. Review the existing items, stores, prices, and price_records tables. The price_records table contains month, week1 through week5, and monthly_avg.
3. Use the SQL files in database/ as references when needed. Do not rerun schema creation or destructive scripts against the existing production database.
4. Verify imports with a read-only queries, example:
```SQL
SELECT
    month,
    COUNT(*) AS total_records,
    COUNT(week1) AS week1_records,
    COUNT(week2) AS week2_records,
    COUNT(week3) AS week3_records,
    COUNT(week4) AS week4_records,
    COUNT(week5) AS week5_records,
    COUNT(monthly_avg) AS finalized_records
FROM price_records
WHERE month >= '2026-09-01'
GROUP BY month
ORDER BY month DESC;
```

Adjust the date filter to the period being verified. Expected monthly records equal the number of tracked items multiplied by participating stores, assuming one record per item/store/month.

## Data Update Workflow
1. Record weekly grocery prices in Google Sheets. Keep item names, package sizes, units, and substitution notes consistent.
2. Review the prices and store column headers against a previously successful CSV. Mark missing observations clearly; do not treat a missing price as a free item.
3. Download the correct weekly tab using File > Download > Comma Separated Values (.csv). Name it `week1.csv`, `week2.csv`, etc., according to its week within the month, not its overall semester week number. Archive earlier months' files separately to avoid importing the wrong data.
4. From grocery-importer/, run the importer using the same month identifier for all weeks of a month. Use YYYY-MM-01 for new months. For example, November 2026 was imported using:
```bash
node import.js week1.csv 2026-11-01
node import.js week2.csv 2026-11-01
node import.js week3.csv 2026-11-01
node import.js week4.csv 2026-11-01 --finalize
```
The example is historical; do not rerun these imports unless correcting verified data. For a five-week collection month, import week 4 without --finalize and add --finalize to week 5 instead. This calculates and stores the monthly averages. If correcting a previously finalized month, verify the affected values and recalculate the averages using the supported finalization workflow.

5. Check the import output for inserted, updated, and skipped records. Investigate unexpected counts or skipped entries before continuing. If adding stores, confirm the store exists in the database, the importer supports its header, and the item/store links can be created correctly.
6. Run the verification query in the Database section. For 33 items and eight stores, expect 264 monthly records when coverage is complete. Check nonpositive values as well as missing fields and compare suspicious values with the original spreadsheet.
7. Refresh the public website and confirm the new month, monthly averages, percentage changes, store and item filters, and Excel export work correctly. The current public version displays months oldest to newest. No manual Render redeployment is normally needed.
8. If backend source code changes, commit and merge the approved changes into main, then manually deploy the latest commit on the existing Render service when needed. Review the deployment logs and test the public API and website. Frontend changes to index.html are published through GitHub Pages instead.
