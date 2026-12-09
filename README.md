![Grocery Store Inflation Tracker Banner](website/assets/grocery-banner.png)

# BC-Basket (Formerly Grocery Store Inflation Tracker)

Link to Group Meeting Notes: https://docs.google.com/document/d/12wIxHZITvYMX94EEUfoCmIPFZYnbcl7tQ3wrw0Mazxk/edit?tab=t.2u7vyan4i8yi

Link to Hand-Off Document For Future Groups: https://docs.google.com/document/d/1IPaZB4fUfsX4hqmfqDeX0cIzWxPe7qWQyINxg5CpEE0/edit?usp=sharing

Link to group slides from Fall 2026: https://www.canva.com/design/DAHU6fyRACw/VckxQJ_HIBxDNFUH6S3ITQ/edit?ui=e30

Link to legacy Website: https://bc-cisc4900.github.io/inflation-tracker/website/WebPivot.html

Link to current Website: https://bc-cisc4900.github.io/inflation-tracker

## Project Description
BC-Basket is a Brooklyn College group project that tracks the weekly prices of essential grocery items across multiple stores and compares local grocery price trends over time. The goal of the project is to organize, store, and display grocery price data so users can observe weekly changes, monthly averages, and inflation-related trends. The project was initially developed by a group during the Spring/Summer 2026 semesters and recently continued by our group during the Fall 2026 semester. We focused on improving the existing system, expanding the amount of stores covered, resolved backend hosting issues, and continue price collection.

### Team Members (Spring/Summer 2026)
- Gabriel Krishtul — Project Manager, Database Architect
- Andrew Castillo-Fajardo — Fullstack Developer
- Yuan Ruan — Frontend Developer
- Mohamed Massoud — Database Architect, Web Developer
- Nicholas Cai — Data Collection, QA

### Team Members (Fall 2026)
- Edmond Mathelier (Project Manager, Database Architect, Data Collection)
- Kenneth Ouy (Data Collection, Frontend Developer)
- Lejla Lukacevic (Data Collection, QA)
- Seth Fernandez (Data Collection, Backend Developer)

## Repository Structure
- `index.html` - Main public-facing website hosted through Github Pages and accessible via the current Bitly link(https://bit.ly/BC-Basket)
- `index.old.html` - Original website design prior to Fall 2026
- `v1.01.html` - earlier redesign version of the website with five-store coverage and CSV export
- `version1.html` - Updated version of the redesigned website with eight-store coverage Excel export
- `version2.html` - Alternative simplified website designed in response to the supervisor's feedback
- `website/` - project website files
- `grocery-importer/` - importer/backend-related files
- `database/` - SQL schema, setup files, and queries
- `docs/` - project documentation, methodology, notes, and test cases
- `tests/` - sample inputs and expected outputs
- `samples/` - backup copy of our 14 weeks of recorded prices and 12-Month Breakdown

### Features
- Weekly grocery price tracking
- Tracks 33 common grocery items across eight grocery stores
- Monthly average price calculation
- Website display of grocery pricing data
- Supabase database support
- Grocery data import support through the `grocery-importer/` folder
- Standardized substitution rules for comparable products
- 12-month breakdown display showing the most recent monthly grocery price trends
- Filtering by store, item and montth range
- Excel export of price live table
- Chronological display of the monthly prices from oldest to newest
- Documentation of methodology and workflow

### Installation Instructions
See:
- `docs/installation.md`
- `database/db_setup_instructions.md`
- `SETUP.md`

### Execution Instructions
See:
- `docs/execution.md`
- `SETUP.md`

**The public website and backend are hosted online. Local setup is only required for development, data importing, testing, or maintenance**

## Technologies Used

### Frontend

- HTML
- CSS
- JavaScript
- SheetJS (Excel export)
- GitHub Pages

### Backend

- Node.js
- Express.js
- Render

### Database and Data Collection
- Supabase
- PostgreSQL
- SQL
- Google Sheets
- CSV files

### Development and Version Control

- Git/Github

### Database Note
Earlier versions of this project used MariaDB/SkySQL. The final handoff version moved toward Supabase/PostgreSQL and Google Sheets as the main data workflow.

Google sheets is used to collect organize and review the weekly grocery price data before importing it into the database.

The Node.js importer communicates directly with the PostgreSQL, while the Express backed retrieves stored grocery price data for the public website.

Some older importer files may still reference MariaDB. Future groups should either update those scripts for Supabase/PostgreSQL or use the final spreadsheet/CSV workflow as the source of truth.

## Hosting and Development

###Frontend

The frontend is hosted through GitHub Pages.

The `index.html` file is the default access point for the public website that is connected to the current bitly link, so any changes must be made through this file in order to update the main website.

### Backend

The Express backend is hosted on Render, it connects to Supabase/PostgreSQL using securely configured environment variables.

Any changes to the backend code must be deployed through Render manually. Importing additional grocery price data into Supabase doesn't require redeployment as the website retrieves the data when refreshed.

### Security Note
Do not commit the following information to the repository:

- Private database passwords
- Supabase service role keys
- Database connection credentials 
- `.env` files
- Editable Google Sheet links to the repository

Private environment variables should be stored locally or configured securely through Render.

Website users should only be able to see the data and filter the live table to their liking. Database imports and modifications should remain restricted to project members.

Public documentation and spreadsheet links should provide view-only access unless otherwise approved by the project supervisor or owner.

## Project Accomplishments

### Spring/Summer 2026

- Established the grocery price collection methodology.
- Completed 14 weeks of grocery price collection.
- Created the original 12-Month Breakdown table.
- Developed the initial project website.
- Established the Supabase/PostgreSQL database workflow.
- Created setup and continuation documentation.
- Prepared the initial handoff for future semester groups.

### Fall 2026

- Continued grocery price collection and maintained historical data.
- Expanded grocery store coverage from five to eight stores.
- Updated the CSV importer to dynamically recognize stores.
- Corrected database insertion issues involving new item and store relationships.
- Configured and hosted the Express backend through Render.
- Connected the publicly hosted frontend to the hosted backend.
- Developed alternative frontend layouts based on supervisor feedback.
- Implemented Excel export functionality
- Explored opportunities to promote the project within the Brooklyn College community.
- Prepared updated project documentation for future semester groups.

## Community Outreach

The Fall 2026 group began exploring ways to increase awareness of BC-Basket within the Brooklyn College community.

Potential outreach opportunities include:

- Brooklyn College Library.
- Student Support Services and the Food Pantry.
- Student organizations.
- Campus flyers.
- Social media.

The purpose of this is to encourage people to better understand grocery price changes and the importance of grocery affordability.


### Current Project Status
The project currently includes:
- Final website hosted through GitHub Pages
- Hosted express backend on Render
- 14 weeks of collected grocery price data
- Final 12-Month Breakdown table
- Google Sheets workflow for data entry and review
- Supabase/PostgreSQL database setup
- Alternative frontend designs
- SQL schema and sample queries
- Documentation for setup, execution, methodology, testing, and future continuation
- Hand-off document for the next semester group

### Documentation
Additional project details are available in the `docs/` folder, including:
- project description
- meeting notes
- methodology
- substitution rules
- team roles
- test cases
- manual fallback procedures

### Future Cohort Documentation
See SETUP.md for setup, deployment, and continuation instructions.
