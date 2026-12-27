# Website QA Templates

Three free templates for shipping client websites without the messy parts: a launch checklist, a client handover document and a bug report template. They're made for web agencies, freelancers and small dev teams who hand sites to clients.

Each template comes as Markdown and as a CSV you can open in Google Sheets or Excel. Use them as they are, or change them to fit how you work.

## Contents

- [Website Launch Checklist Template](#website-launch-checklist-template)
- [Website Handover Document Template](#website-handover-document-template)
- [Website Bug Report Template](#website-bug-report-template)
- [How to use the files](#how-to-use-the-files)
- [License](#license)

You can also grab these templates, plus copy-ready versions, at [launchqa.io/templates](https://launchqa.io/templates?utm_source=github&utm_medium=referral&utm_campaign=templates).

## Website Launch Checklist Template

Files: [website-launch-checklist.md](website-launch-checklist/website-launch-checklist.md) and [website-launch-checklist.csv](website-launch-checklist/website-launch-checklist.csv)

Check a website before launch with 64 specific tests for SEO, forms, links, mobile, performance, security and redirects. It's for web agencies, freelancers and anyone launching a website.

Each check explains how to verify it and whether it should block launch. Assign an owner, record the status and add notes as you go.

What's included:

- SEO and indexing checks for noindex, canonical tags, robots.txt and sitemaps
- Form and email delivery tests, including spam and email authentication
- Links, mobile layouts, accessibility and performance
- HTTPS, security headers, analytics and legal pages
- A redirect map for redesigns and migrations
- A final launch approval section

How to use it: make a copy for each project and mark anything that doesn't apply as N/A. Don't launch while a check marked "Yes" under Blocks launch is failing. Run the checks on staging, then repeat the important ones on the production domain after launch.

## Website Handover Document Template

Files: [website-handover-document.md](website-handover-document/website-handover-document.md) and [website-handover-document.csv](website-handover-document/website-handover-document.csv)

Hand a finished website to a client with a clear record of accounts, hosting, DNS, training, warranty terms and sign-off. It works as a client handoff record for web agencies and freelance developers.

What's included:

- An inventory of accounts and how access was transferred, without storing passwords or keys
- Hosting, DNS, backups, deployment and rollback details
- Subscriptions, renewals and delivered files
- A CMS training checklist
- The warranty window and a policy for separating bugs from change requests
- Known issues and sign-off for both sides

How to use it: make one copy per project and fill it in before final delivery. Replace the bracketed placeholders, delete rows for services the project doesn't use, and go through it with the client on your handover call. Never write passwords or keys in it. Record where access lives and how it was transferred instead.

## Website Bug Report Template

Files: [website-bug-report.md](website-bug-report/website-bug-report.md) and [website-bug-report.csv](website-bug-report/website-bug-report.csv)

Collect website bug reports that developers can reproduce, and sort each one into a bug or a change request. Clients, teammates or you can use it, and each report covers one problem.

What's included:

- Steps to reproduce, expected result and actual result
- Device, browser and environment details
- Guidance for screenshots and other evidence
- Four severity levels with website examples
- Triage questions to decide whether a report is a bug, a change request or an external issue
- Fix and retest tracking, a filled-in example and a bug tracker

How to use it: send it to your client before they start reviewing the site. They can fill in the first sections without technical knowledge, and the developer or project lead completes the triage section. Keep one problem per report.

## How to use the files

- **Markdown:** open the `.md` file, copy it into your notes app, docs or repo, and fill it in. GitHub shows the tables nicely if you just want to read through one first.
- **CSV:** open the `.csv` file in Google Sheets (File > Import > Upload) or in Excel (Data > From Text/CSV). Each CSV has the same sections as the Markdown version, so you get a spreadsheet you can filter by status or owner.

## About LaunchQA

[LaunchQA](https://launchqa.io/?utm_source=github&utm_medium=referral&utm_campaign=templates) is an autonomous AI QA engineer that tests client websites and web apps before launch for agencies, freelancers, indie devs and small SaaS teams. There's also a free [pre-launch website check](https://launchqa.io/tools/pre-launch-website-check?utm_source=github&utm_medium=referral&utm_campaign=templates) you can run alongside these templates.

## License

These templates are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You can use, share and adapt them, including commercially, as long as you give credit.
