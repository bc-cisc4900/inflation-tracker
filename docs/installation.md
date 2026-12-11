# Installation Instructions

These instructions explain how future group members can prepare a local development environment for BC-Basket and access the existing hosted services. The public website already runs through GitHub Pages and retrieves grocery price data from the Express backend hosted on Render. Website visitors do not need to install any software.

## Clone the Repository

Before beginning, make sure the following are available:
* Git for version control.
* Node.js and npm for the backend and grocery importer.
* A code editor, such as Visual Studio Code, and a terminal.
* A web browser and, optionally, Python 3 for serving the frontend locally.
* Authorized access to the project's database, Google Sheets collection workbook, and access to Render web service.

  Check the installed software versions:
  
```bash
git --version
node --version
npm --version
```

Clone the GitHub repository to your local machine and enter the project folder:

```bash
git clone https://github.com/bc-cisc4900/inflation-tracker.git
cd inflation-tracker
```

If the repository was downloaded and extracted as a ZIP from the main branch instead, the folder will normally be named inflation-tracker-main. Cloning through Git is recommended for contributors who need to commit and push changes.

## Website Setup
1. Open the main inflation-tracker/ project folder in a code editor.
2. Locate the root-level index.html file. This is the current public website hosted through GitHub Pages.
3. Edit the HTML, CSS, or JavaScript as needed. Use a separate branch for proposed changes and review them before merging into main.
4. Keep the frontend's API_BASE configured to the existing public Render service for production:
```bash
   const API_BASE = "https://inflation-tracker-heg5.onrender.com";
```
6. After approved changes are merged, confirm that GitHub Pages has published the updated website. Review the repository's Settings > Pages and Actions if deployment fails.

Other HTML files, including version1.html, version2.html, and the older files in website/, are retained for reference or alternative designs. Editing those files does not automatically update the root-level public website. Check the repository for exact filenames before making changes.
* Public website: https://bc-cisc4900.github.io/inflation-tracker/
* Short link: https://bit.ly/BC-Basket
Uploading files to the Brooklyn College UNIX web server is no longer required for the current public website.

## Grocery Importer Setup

1. Open the `grocery-importer/` folder.
2. Install required Node.js packages using:
   `npm install`
3. Review `package.json` for dependencies and scripts.
4. Locate the main application files:
   
   | File |	Purpose |
   | ---- | ------- |
   | `import.js` | Imports weekly grocery price CSV files into Supabase and supports monthly finalization. |
   | `server.js`	| Runs the Express backend and returns grocery price data through API endpoints. |
   | `package.json` | Defines Node.js dependencies and startup scripts. |
   | `.env` |	Local database connection settings; create this file as described below. |
   
   ---
6. Obtain authorized database access and configure the local .env file before running the backend or importing prices.

Google Sheets is still used for weekly data collection. Export the appropriate weekly tab as a CSV file for the importer; the website's Excel export is a separate feature intended for users reviewing price data. Detailed import commands, monthly week numbering, finalization, and verification procedures are covered in `SETUP.md` and `execution.md`.

## Database Setup

The project now uses the existing Supabase/PostgreSQL database. The earlier MariaDB and Brooklyn College UNIX setup instructions are retained only as historical context; they are not required to operate the current system.

1. Obtain authorized access to the existing Supabase project dashboard through past group members
2. Locate the PostgreSQL connection information in Supabase. If the direct connection fails because your network does not support IPv6, use the IPv4-compatible session pooler connection. Use the host, port, username, and database name from the same connection configuration.
3. Create a file named .env inside the local grocery-importer/ directory. Add the following settings, replacing all placeholders with the authorized values:
```env
   DB_HOST=<PostgreSQL host or session pooler host>
   DB_PORT=5432
   DB_USER=<PostgreSQL username>
   DB_PASSWORD=<database password>
   DB_NAME=postgres
   PUBLIC_READ_ONLY=true
   PUBLIC_ANONYMIZE_STORES=true
```
   The port and database name above are examples based on the documented configuration. Confirm them against the connection information supplied by Supabase. Do not use the Supabase HTTPS project URL as DB_HOST.
5. Confirm that .env is excluded by .gitignore. Do not commit passwords, connection strings, private keys, or recovery information to GitHub.
6. Review the existing tables (items, stores, prices, and price_records) in Supabase. The existing database contains historical and Fall 2026 price data.
7. Use the SQL Editor to verify authorized database access with a read-only query, for example:

## Local Development

The website can be previewed locally by opening the root-level `index.html` file in a web browser. To test the backend locally, navigate to the `grocery-importer/` folder and run `npm start`.
