# Website Bug Report Template

Use this website bug report to describe one problem clearly enough that someone else can reproduce it. Clients can fill in the first sections without technical knowledge. The developer or project lead completes the triage section.

## How to use this template

- Report one problem per report. If the menu is broken and the contact form fails, create two reports.
- Don't include passwords, payment details or personal information about other people. Use a test account where possible.
- If you can't fill in a field, write "Not sure". A partial report is still useful.

## Report details

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Report ID | [BUG-001] | Reporter | Not started |  |
| Short title | [What is broken, where, and under what condition. Example: Contact form shows an error on iPhone Safari] | Reporter | Not started |  |
| Reported by and date | [Name, YYYY-MM-DD] | Reporter | Not started |  |
| Page URL | [Full URL of the page where it happened] | Reporter | Not started |  |
| Environment | [Production / Staging / Local] | Reporter | Not started |  |
| Frequency | [Every time / Sometimes / Happened once] | Reporter | Not started |  |
| First noticed | [Date and time with time zone, and whether it worked before] | Reporter | Not started |  |

## Steps to reproduce

1. Start from: [Page URL, and whether you were logged in or logged out]
2. Action 1: [Exactly what you clicked, typed or selected]
3. Action 2: [Next action]
4. Action 3: [Next action]
5. Result: [What happened]

## Expected vs actual result

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Expected result | [What should have happened] | Reporter | Not started |  |
| Actual result | [What happened instead. Copy the exact error message.] | Reporter | Not started |  |
| Workaround | [Another way to complete the task, or none] | Reporter | Not started |  |
| Impact | [Who is affected and what they can't do] | Reporter | Not started |  |

## Environment

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Device | [For example, iPhone 15, Windows laptop] | Reporter | Not started |  |
| Operating system | [For example, iOS, Windows 11] | Reporter | Not started |  |
| Browser and version | [For example, Safari, Chrome or Firefox. Include the version if you know it.] | Reporter | Not started |  |
| Screen size or orientation | [For example, phone in portrait, desktop at 1440 px] | Reporter | Not started |  |
| User role | [Logged out / Customer / Editor / Admin] | Reporter | Not started |  |
| Network or location | [Wi-Fi, mobile data, VPN, country, if relevant] | Reporter | Not started |  |
| Release or version | [Build or release, if known] | Developer | Not started |  |

## Screenshots and evidence

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Screenshots | [Attach or link images] | Reporter | Not started |  |
| Screen recording | [Link, especially for intermittent problems or multi-step issues] | Reporter | Not started |  |
| Console errors | [Optional. Open DevTools > Console and copy red error messages.] | Developer | Not started |  |
| Failed network requests | [Optional. DevTools > Network: request URL, method, status code and time.] | Developer | Not started |  |

- Capture the whole problem area, including the address bar if it helps. Mark the exact spot with an arrow or box.
- For a mobile issue, take the screenshot on the phone itself.
- Blur or crop personal data, account details and tokens before sharing.
- Check that links to files are visible to the person receiving the report.
- If you share a network log (HAR file), remove cookies and authorization headers first.

## Severity definitions

Severity describes how much damage the problem causes. The project lead sets priority separately, based on severity, deadlines and how many people are affected.

| Severity | Definition | Website example | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| S1 Critical | The site is down, a core task is impossible, or data or security is at risk. No reasonable workaround. | Checkout fails for everyone, the main contact form loses all messages, or private data is visible. |  |  |  |
| S2 High | An important feature is broken for some users or on a supported device, but a workaround exists or only part of the site is affected. | The mobile menu can't be opened on iPhone, or a key page has noindex left on. |  |  |  |
| S3 Medium | A feature behaves incorrectly, but users can still complete the main task. | A product filter resets unexpectedly, or a secondary page has a broken link. |  |  |  |
| S4 Low | A minor visual or text problem with little effect on use. | Uneven spacing, a small typo or a misaligned icon. |  |  |  |

## Triage: bug vs change request

The project lead fills this in. Compare the report with the approved scope and the record of what was tested at handover.

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| 1. Was the expected behavior agreed? | [Yes / No / Unclear]. Link to the proposal, approved design or change request. | Project lead | Not started |  |
| 2. Can the team reproduce it? | [Yes / No / Intermittent]. Note the environment used. | Developer | Not started |  |
| 3. What did the handover record show? | [Passed / Failed / Not tested / Not yet handed over] | Project lead | Not started |  |
| 4. Did anything change since launch? | [Content edit, plugin update, deployment, DNS, third-party outage, or nothing found] | Developer | Not started |  |
| 5. Is it within the warranty window? | [Yes / No / Not applicable]. Warranty end date: [YYYY-MM-DD] | Project lead | Not started |  |
| Decision | [Bug / Change request / External issue / Duplicate / Cannot reproduce / Needs more information] | Project lead | Not started |  |
| Reason for the decision | [One or two sentences the client can understand] | Project lead | Not started |  |
| Cost and approval | [Covered by warranty / Estimate sent / Approved by client on YYYY-MM-DD] | Project lead | Not started |  |

| Decision | Use it when | Next step | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Bug | The site doesn't match the agreed behavior. | Assign a developer, fix it and retest. |  |  |  |
| Change request | The site works as agreed, and someone wants different or additional behavior. | Send an estimate and wait for approval before starting. |  |  |  |
| External issue | A third-party service or a later change by someone else caused the problem. | Explain the evidence and offer a separate fix if needed. |  |  |  |
| Duplicate | Another report describes the same problem. | Link to the original report and close this one. |  |  |  |
| Cannot reproduce | The team followed the steps and didn't see the problem. | Ask for a recording or more details, and keep the report open until resolved. |  |  |  |

## Resolution and retest

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Assigned to | [Name] | Project lead | Not started |  |
| Severity and priority | [S1 to S4] / [P1 to P4] | Project lead | Not started |  |
| Current status | [New / Triaged / In progress / Ready for retest / Closed] | Project lead | Not started |  |
| Fix | [What changed, with a link to the release or commit] | Developer | Not started |  |
| Retest result | [Pass / Fail]. Repeat the original steps and check related pages. | Tester | Not started |  |
| Verified by and date | [Name, YYYY-MM-DD, environment] | Tester | Not started |  |

## Example report

This is a made-up example showing the level of detail to include.

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Short title | Contact form shows a success message but no email arrives | Reporter | Example |  |
| Page URL | https://example.com/contact | Reporter | Example |  |
| Steps | 1. Open /contact in a private window. 2. Enter a test name and email. 3. Click Send message. | Reporter | Example |  |
| Expected result | A success message appears and the message arrives at the business inbox. | Reporter | Example |  |
| Actual result | A success message appears. After 10 minutes, nothing is in the inbox or spam folder. | Reporter | Example |  |
| Environment | Production, Windows 11, Chrome, logged out. Also happened on iPhone Safari. | Reporter | Example |  |
| Evidence | Screenshot of the success message and the time of submission. | Reporter | Example |  |
| Triage | Bug, S1 Critical. Delivery to the business inbox was in scope, and the form passed its test at handover. | Project lead | Example |  |

## Bug tracker

| Report ID | Title | Severity | Decision | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| BUG-001 |  |  |  |  | New |  |
| BUG-002 |  |  |  |  |  |  |
| BUG-003 |  |  |  |  |  |  |
| BUG-004 |  |  |  |  |  |  |
| BUG-005 |  |  |  |  |  |  |

---

Optional: run the free [contact form tester](https://launchqa.io/tools/contact-form-tester?utm_source=github&utm_medium=referral&utm_campaign=templates) alongside this template. From [launchqa.io](https://launchqa.io/?utm_source=github&utm_medium=referral&utm_campaign=templates).
