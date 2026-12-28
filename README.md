# Perception Portal

A leadership portal for the Perception Foundation, which runs through school, university and community chapters in the US and abroad. It gives every level of the organisation, from a chapter president to the Co-CEOs, one place to file reports, review the level below and find the right documents.

**[Open the live demo](https://guczyslaw.github.io/perception-portal-demo/)**. It runs on made-up chapters and numbers and is not connected to the foundation's website.

## What it does

- **Five levels, one sign-in.** Local chapter, state or country, regional, executive and C-Suite each see their own pages and nothing above their level.
- **Monthly impact reports.** Chapter presidents file 18 figures (members, events, volunteer hours, sensory kits, funds) plus a short narrative. Late submissions are counted in days against the Day 5 deadline.
- **Reports that roll up.** State, country and regional reports are calculated from the chapter reports beneath them, so leaders add their assessment without retyping totals.
- **A review chain.** Each report goes to the level above, lands in that person's inbox and is marked reviewed.
- **Dashboards by scope.** A state president sees their state, a regional VP their region, the C-Suite everything. The four executive departments (Chapter Management, Fundraising, Partnerships, Social Media) each get their own.
- **Chapter applications without the spreadsheets.** A submission of the website join form is logged, checked for duplicates and sent to the regional director who interviews for that state or country. Approving it adds the chapter to the global directory and asks the State or Country President to welcome it.
- **The rest of the job.** Meeting calendar with Zoom links, resource hubs for each level, reminders for missing reports, and a people-and-roles page for adding leaders.

## How it's built

- **One HTML file**, no framework and no dependencies. Anything you add in the demo lives in that browser tab only.
- **Locked down.** A strict Content Security Policy blocks all network requests, every action re-checks the signed-in role, and all input is validated and escaped.
- **Ready for production.** The same access rules are written as a Wix Velo backend for the foundation's own site, where every permission decision runs on the server. That code is not yet deployed and is not in this repository.

## Run it locally

Open `index.html` in a browser.
