# Website Handover Document Template

A website handover document records everything a client needs to own, run and maintain their website after launch. Fill in this handoff document before final delivery, walk through it with the client, and have both sides sign it.

## How to use this document

- Make one copy per project. Delete rows for services the project doesn't use, or mark them N/A.
- Use the statuses Not started, In progress, Done, Blocked and N/A.
- **Never write passwords, API keys, recovery codes or private keys in this document.** Record where access lives and how it was transferred. Transfer access through the provider's own invitation flow or a password manager.
- Replace the bracketed placeholders before sending the document to the client.

## Project details

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Client and main contact | [Business name, contact name, role, email] |  | Not started |  |
| Agency or developer | [Name, email] |  | Not started |  |
| Live website | [https://example.com] |  | Not started |  |
| Staging website | [URL, or none] |  | Not started |  |
| Launch date | [YYYY-MM-DD] |  | Not started |  |
| Handover date | [YYYY-MM-DD] |  | Not started |  |
| Approved scope | [Link to proposal, statement of work and approved change requests] |  | Not started |  |
| Delivered version | [CMS version, framework version, release or commit] |  | Not started |  |

## Accounts and credentials transfer

The client should own the accounts that control their domain, hosting, content and data. Invite the client as an owner or admin, confirm they can sign in, and only then reduce or remove agency access.

| Account | Provider or location | Client account | Access level | Transfer method | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Domain registrar | [Provider] | [Client login email] | Owner | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| DNS provider | [Provider] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Hosting or deployment platform | [Provider] | [Client login email] | Owner | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| CMS admin | [CMS and admin URL] | [Client login email] | Administrator | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Code repository | [Repository URL] | [Client organization or user] | Owner or admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Business email | [Provider] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Transactional email service | [Provider] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Google Analytics | [Property name and ID] | [Client login email] | Administrator | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Google Search Console | [Property] | [Client login email] | Owner | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Tag Manager | [Container ID] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Payment provider | [Provider, live account name] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| CRM, newsletter and booking tools | [Provider] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| CDN, security and monitoring | [Provider] | [Client login email] | Admin | [Invitation / ownership transfer / password manager] | Agency | Not started |  |
| Premium themes, plugins, fonts and stock assets | [Vendor and license name] | [Account holding the license] | Owner | [Invitation / ownership transfer / password manager] | Agency | Not started |  |

## Access cleanup

| Task | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Confirm client sign-in | Client signs in to each critical account themselves and confirms access. | Client | Not started |  |
| Set up recovery | Client stores recovery codes and sets their own recovery email and two-factor authentication. | Client | Not started | Don't copy recovery codes into this document. |
| Rotate shared secrets | Rotate any passwords or API keys that were shared during the project or used by temporary contractors. Update production settings and retest. | Developer | Not started |  |
| Move billing | Confirm the client's payment method is on subscriptions they now own. | Client | Not started |  |
| Remove temporary users | Delete test accounts and remove contractors who no longer need access. | Developer | Not started |  |
| Agree on remaining agency access | [List accounts the agency keeps, access level, reason and review date] | Agency | Not started |  |

## Hosting and DNS

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Hosting provider and plan | [Provider, plan, project or site name] | Agency | Not started |  |
| Preferred domain | [https://example.com or https://www.example.com] | Agency | Not started |  |
| Domain registrar and renewal | [Registrar, renewal date, auto-renew on or off, who pays] | Client | Not started |  |
| Nameservers | [List current nameservers] | Developer | Not started |  |
| DNS records | [Record type, name, current value and purpose for A, AAAA, CNAME, MX and TXT records. Link to an export if there are many.] | Developer | Not started |  |
| SSL certificate | [Who issues it, whether it renews automatically, expiry date if manual] | Developer | Not started |  |
| How to deploy a change | [Branch, build command or publish button, and where to see deployment logs] | Developer | Not started |  |
| How to roll back | [Steps to restore the previous release and who can do it] | Developer | Not started |  |
| Environment variables | [List variable names only and where they are stored] | Developer | Not started |  |
| Backups | [What is backed up, frequency, retention, location and date of last restore test] | Developer | Not started |  |
| Caching and CDN | [Provider and how to clear the cache] | Developer | Not started |  |
| Scheduled jobs and webhooks | [Job or webhook, purpose, destination and where to check failures] | Developer | Not started |  |
| Monitoring | [Uptime or error monitoring tool and who receives alerts] | Developer | Not started |  |

Changing nameservers or deleting DNS records can stop the client's email even if the website still loads. Keep a dated copy of the DNS zone with this document.

## Subscriptions and renewals

| Service | Cost and billing cycle | Renewal date | Paid by | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| [Domain] | [Cost] | [YYYY-MM-DD] | [Client] | Client | Not started |  |
| [Hosting] | [Cost] | [YYYY-MM-DD] | [Client] | Client | Not started |  |
| [Plugin, theme or app license] | [Cost] | [YYYY-MM-DD] | [Client] | Client | Not started | [What stops working if it expires] |

## Delivered files

| File or asset | Location | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Source code | [Repository or archive location] | Agency | Not started |  |
| Design files and brand assets | [Logos, fonts, colors, design file links] | Agency | Not started |  |
| Content and media exports | [Location] | Agency | Not started |  |
| Completed launch checklist | [Link to the dated checklist] | Agency | Not started |  |
| Redirect map | [Link] | Agency | Not started |  |
| Licenses | [List of licenses and where proof is stored] | Agency | Not started |  |

## CMS training

Training date: [YYYY-MM-DD]. Attendees: [Names]. Recording or guide: [Link]. Have the client perform each task themselves during the session.

| Task | Instructions or guide | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Sign in and reset a password | [CMS login URL and password reset steps] | Client | Not started |  |
| Edit an existing page | [Where to edit, preview and publish. Explain the difference between saving a draft and publishing.] | Client | Not started |  |
| Create a blog post or news item | [Steps, required fields, categories and author] | Client | Not started |  |
| Upload images and files | [Recommended image size and format, and how to add alt text] | Client | Not started |  |
| Edit navigation and footer | [Location of menus and global settings] | Client | Not started |  |
| Update SEO settings | [Where to edit page titles, meta descriptions and social images. Show which settings can hide a page from search.] | Client | Not started |  |
| View form submissions | [Where submissions are stored and how to change notification recipients] | Client | Not started |  |
| Restore an earlier version | [Revision history or backup restore steps] | Client | Not started |  |
| Add or remove a user | [Who can manage users and which role to give editors] | Client | Not started |  |
| Run updates safely | [Back up first, update on staging if available, then check key pages and forms] | Client | Not started |  |

## Warranty window

Fill this in to match the signed contract. The values in brackets are placeholders, not fixed terms. This template is not legal advice.

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Warranty length | [For example, 30 calendar days] | Agency | Not started |  |
| Warranty starts | [Launch date or written acceptance date, as stated in the contract] | Agency | Not started |  |
| Warranty ends | [YYYY-MM-DD] | Agency | Not started |  |
| Covered browsers and devices | [List from the approved scope] | Agency | Not started |  |
| Where to report problems | [Support email or form. Ask the client to use one bug report per issue.] | Agency | Not started |  |
| Support hours | [Days, hours and time zone] | Agency | Not started |  |
| Response targets | [Response time for critical, high, medium and low issues] | Agency | Not started |  |
| Support after the warranty | [Maintenance plan, hourly rate or contact for a quote] | Agency | Not started |  |

## Bug vs change request policy

A bug is when the site doesn't do what the agreed scope says it should. A change request asks for something new or different from what was approved.

| Type | Example | How it is handled | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Bug | The contact form says the message was sent, but the agreed recipient never receives it. | Fixed at no extra charge if reported during the warranty window. | Agency | Not started |  |
| Change request | Add a budget dropdown to the contact form after approving the original form. | Agency sends an estimate for cost and timing. Work starts after written approval. | Agency | Not started |  |
| Missed requirement | The client expected a second language that wasn't in the proposal. | Handled as a change request. | Agency | Not started |  |
| External or post-handoff issue | A plugin the client installed breaks the layout, or a third-party service goes down. | Agency investigates and sends an estimate. Not covered unless the contract says otherwise. | Agency | Not started |  |

To classify a report, check three things in order: Was the expected behavior in the agreed scope? Did it work at handover, according to the saved launch checklist? Did something change afterward, such as a content edit, plugin, DNS record or third-party service? If the cause is unclear, the agency investigates before billing.

## Known issues and deferred work

| Issue | Impact and workaround | Planned resolution | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| [Issue or none] | [Impact] | [Date or decision] |  | Not started |  |

## Sign-off

By signing, the client confirms that they received the website and the access listed above, completed or declined the training, and accepted the known issues listed in this document.

| Item | Details | Owner | Status | Notes |
| --- | --- | --- | --- | --- |
| Client decision | [Accepted / Accepted with known issues / Not accepted] | Client | Not started |  |
| Client name and role | [Name, role] | Client | Not started |  |
| Client signature and date | [Signature or link to approval email, YYYY-MM-DD] | Client | Not started |  |
| Agency name and role | [Name, role] | Agency | Not started |  |
| Agency signature and date | [Signature, YYYY-MM-DD] | Agency | Not started |  |

---

Optional: run the free [pre-launch website check](https://launchqa.io/tools/pre-launch-website-check?utm_source=github&utm_medium=referral&utm_campaign=templates) alongside this template. From [launchqa.io](https://launchqa.io/?utm_source=github&utm_medium=referral&utm_campaign=templates).
