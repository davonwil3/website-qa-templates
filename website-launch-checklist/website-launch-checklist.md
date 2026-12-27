# Website Launch Checklist Template

Use this website launch checklist to test a site before it goes live and again on the production domain after launch. It works for agency client sites, freelance projects and your own web apps. You don't need any paid tool to complete it.

**Client:** [Client name]  
**Production URL:** [https://example.com]  
**Staging URL:** [Staging URL]  
**Planned launch date:** [YYYY-MM-DD]  
**Build tested:** [Commit or release]  
**Supported browsers and devices:** [List]

## How to use this checklist

1. Make a copy for each project and assign an owner to every check. The Owner column starts with a suggested role, which you can replace with a name.
2. Set Status to Not started, In progress, Pass, Fail, Blocked or N/A. If you mark something N/A, write a short reason in Notes.
3. Don't launch while any check marked Yes under Blocks launch is failing.
4. In Notes, record evidence such as the URL tested, the date or a link to a bug report. Don't put passwords or API keys in this document.
5. Save a copy of the completed checklist with the client handoff document.

## Before you start

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-01 | Confirm the release | Record the production domain, the build or commit being tested, and a link to the approved scope. | Yes | Agency | Not started | Test the build that will ship. If a new build goes out, repeat the critical checks. |
| QA-02 | Agree on supported devices | List the browsers, phones and screen sizes the project supports, and name one person who can approve launch. | Yes | Agency | Not started |  |
| QA-03 | Check production configuration | Confirm production uses its own environment variables, live payment keys, live webhook endpoints and production OAuth redirect URLs. Search the rendered pages for staging URLs, localhost links and placeholder text. | Yes | Developer | Not started | Record only whether settings are correct. Never paste keys or passwords here. |
| QA-04 | Take a backup and plan a rollback | Create a backup of the current site and database, confirm how to restore it, and write down who rolls back and how. | Yes | Developer | Not started |  |

## SEO and indexing

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-05 | Remove noindex from public pages | View the source and check for `<meta name="robots" content="noindex">` or none. Run curl -I on the homepage and a few key pages and check the X-Robots-Tag header. Repeat for each page template, including blog posts and product pages. | Yes | Developer | Not started | WordPress: Settings > Reading > Search engine visibility. Also check SEO plugin settings per page. |
| QA-06 | Keep private pages out of search | Confirm thank-you pages with sensitive data, account pages, internal search results and staging are excluded as agreed. Protect staging with a password rather than relying on robots.txt. | No | Developer | Not started |  |
| QA-07 | Check canonical tags | View source on each page template. There should be one canonical link, using the absolute HTTPS production URL. Key pages should usually point to themselves, and the canonical target should return 200. | Yes | Developer | Not started | A canonical pointing to staging or a preview domain is a launch blocker. |
| QA-08 | Check robots.txt | Open https://yourdomain.com/robots.txt. Make sure it doesn't contain Disallow: / for the whole site, doesn't block CSS or JavaScript needed to render pages, and includes a Sitemap line with the production sitemap URL. | Yes | Developer | Not started | robots.txt controls crawling. It doesn't replace noindex, and a blocked page can't show Google its noindex tag. |
| QA-09 | Check the XML sitemap | Open the sitemap and confirm it returns 200. Every URL should be on the production domain, return 200, be indexable and match its own canonical. Remove staging, redirected and deleted URLs. | Yes | Developer | Not started |  |
| QA-10 | Verify Search Console | Make sure the client owns a verified Google Search Console property for the live domain. After launch, submit the sitemap and use URL Inspection on the homepage and a few important pages. | No | Agency | Not started | Bing Webmaster Tools is optional. |
| QA-11 | Check titles and meta descriptions | Each important page needs a unique, accurate title and meta description. Check one page of every template, including generated pages. | No | Agency | Not started |  |
| QA-12 | Check headings and social previews | Each page should have a clear H1 and a logical heading order. Check Open Graph title, description and image, and paste a few URLs into a messaging app or social preview tool. Use absolute production URLs for preview images. | No | Agency | Not started | Platforms cache old previews, so recheck after changing an image. |
| QA-13 | Check structured data and language versions | If the site has structured data, test it with Google's Rich Results Test. If it has multiple languages, check the html lang attribute and make sure hreflang links point to live pages and reference each other. | No | Developer | Not started |  |

## Forms and email delivery

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-14 | Inventory every form | List contact, quote, newsletter, booking, search, signup, login and checkout forms, including embedded forms and pop-ups. | Yes | Agency | Not started |  |
| QA-15 | Submit valid test entries | Submit each form with a unique test name, such as TEST-contact-01. Confirm the success message or redirect, and confirm the entry reaches the real recipient inbox and any CRM, spreadsheet or database. | Yes | Agency | Not started | A success message only means the page accepted the submission. Check the receiving end. |
| QA-16 | Check email contents and replies | Verify every field appears in the email. Check the From name and address, then click Reply and confirm it goes to the address entered in the form. Check auto-replies sent to the visitor too. | Yes | Agency | Not started |  |
| QA-17 | Check spam and email authentication | Send tests to at least one Gmail or Outlook address and check spam. In Gmail, open Show original and check SPF, DKIM and DMARC. Keep only one SPF record per domain. | Yes | Developer | Not started |  |
| QA-18 | Test validation and errors | Submit empty required fields, an invalid email, very long text and names with apostrophes or accents. Errors should be specific and shouldn't erase what the visitor typed. | No | Developer | Not started |  |
| QA-19 | Test double submission and spam protection | Click submit twice quickly and confirm only one entry is created. Confirm a normal visitor can pass the CAPTCHA or honeypot, including on mobile. | No | Developer | Not started |  |
| QA-20 | Test file uploads | If a form accepts files, upload an allowed file and confirm the recipient can open it. Try a file that's too large or the wrong type and confirm it's rejected. | No | Developer | Not started |  |
| QA-21 | Test account and payment emails | If the site has accounts or payments, complete signup, email verification, password reset, checkout success and checkout failure. Confirm links in emails open the production domain. | Yes | Developer | Not started | Use the payment provider's test mode first. Any live payment test needs the client's agreement. |
| QA-22 | Clean up test data | Delete or label test entries in the CMS, CRM, mailing list and order system so the client doesn't contact test leads. | No | Agency | Not started |  |

## Links

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-23 | Crawl for broken links | Crawl the whole site and fix 404s, server errors and links to staging. Check the header, footer, body content, buttons and downloadable files. | Yes | Developer | Not started |  |
| QA-24 | Check external links and downloads | Open important external links, PDFs and documents while logged out or in a private window. A file that opens for you may still be private to everyone else. | Yes | Agency | Not started |  |
| QA-25 | Check email, phone and anchor links | Click mailto:, tel:, map and #anchor links. Confirm the address or number is correct and that fixed headers don't cover the target section. | No | Agency | Not started |  |
| QA-26 | Check navigation and the 404 page | Open every menu, dropdown and footer link. Visit a URL that doesn't exist and confirm the server returns a real 404 status and a useful page with a way back. | No | Developer | Not started |  |
| QA-27 | Check link behavior | Links that open a new tab should use rel="noopener" when needed. Link text should describe where the link goes. No link should point to # or an empty URL. | No | Developer | Not started |  |

## Mobile and accessibility

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-28 | Test on real phones | Open the main pages on at least one iPhone with Safari and one Android phone with Chrome, or the devices agreed in scope. | Yes | Agency | Not started |  |
| QA-29 | Check narrow and wide layouts | Check widths around 320, 375, 768 and 1440 pixels. Look for horizontal scrolling, cut-off text, overlapping elements and images that overflow. | Yes | Developer | Not started |  |
| QA-30 | Check touch controls | Open and close the mobile menu, sliders, accordions, modals and cookie banner by touch. Buttons should be easy to tap and nothing should trap the user. | Yes | Agency | Not started |  |
| QA-31 | Fill in forms on a phone | Check that email fields bring up the email keyboard, phone fields bring up the phone keypad, and the keyboard doesn't hide the submit button. | No | Agency | Not started |  |
| QA-32 | Check keyboard use and focus | Tab through the main navigation and a form without a mouse. Every control should be reachable, show a visible focus indicator and work with Enter or Space. Escape should close modals. | No | Developer | Not started |  |
| QA-33 | Check images, labels and contrast | Informative images need useful alt text, decorative images need empty alt text, and every form field needs a visible label. Check text contrast and zoom the page to 200%. | No | Developer | Not started |  |

## Performance

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-34 | Run PageSpeed Insights | Test the homepage and one page of each main template on mobile and desktop. Aim for LCP of 2.5 seconds or less, INP of 200 milliseconds or less, and CLS of 0.1 or less, which are Google's thresholds for good Core Web Vitals. | No | Developer | Not started | Lab tests don't measure real-user INP directly. Record the scores and the date. |
| QA-35 | Optimize images and video | Serve appropriately sized WebP or AVIF images, set width and height to prevent layout shifts, and lazy-load images below the fold. Don't lazy-load the main image at the top of the page. | No | Developer | Not started |  |
| QA-36 | Check caching and compression | In DevTools > Network, confirm text files are compressed with gzip or Brotli and static assets have sensible Cache-Control headers. | No | Developer | Not started |  |
| QA-37 | Remove unused scripts | Remove leftover staging scripts, duplicate analytics tags, unused chat widgets and old A/B testing code. | No | Developer | Not started |  |
| QA-38 | Test on a slower connection | Load a key page with network throttling in DevTools and confirm the main content and calls to action still appear and work. | No | Developer | Not started |  |

## HTTPS and security headers

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-39 | Check HTTPS and certificates | Confirm the certificate is valid for both the root domain and www, isn't expired, and is set to renew automatically. | Yes | Developer | Not started |  |
| QA-40 | Check for mixed content | Look in the browser console for HTTP images, scripts, fonts or iframes on HTTPS pages. | Yes | Developer | Not started |  |
| QA-41 | Review security headers | Run curl -I on the live site and review Strict-Transport-Security, X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy, and clickjacking protection through Content-Security-Policy frame-ancestors or X-Frame-Options. | No | Developer | Not started | Start with a short HSTS max-age and increase it once HTTPS works everywhere. Add includeSubDomains only if every subdomain supports HTTPS. |
| QA-42 | Check Content Security Policy | If a CSP is set, test it in report-only mode first, then confirm forms, analytics, embeds and payments still work when it's enforced. | No | Developer | Not started |  |
| QA-43 | Check access and exposed files | Log out and try to open admin pages. Confirm .env files, .git folders, backups and debug pages aren't publicly accessible. Check that each user role only sees what it should. | Yes | Developer | Not started |  |
| QA-44 | Update software and secure admin accounts | Apply pending CMS, plugin and dependency updates. Remove temporary accounts, enable two-factor authentication for admins, and turn off public debug output. | Yes | Developer | Not started |  |

## Analytics

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-45 | Confirm the production tracking ID | Check that GA4 or another analytics tool uses the client's production ID and appears once on every page template. | Yes | Developer | Not started |  |
| QA-46 | Verify events in real time | Open GA4 Realtime or DebugView, visit several pages and submit a test form. Confirm page views and key events fire once, and that client-side navigation in single-page apps records new page views. | No | Developer | Not started |  |
| QA-47 | Check consent behavior | In a private window, accept and reject cookies separately. Confirm analytics and advertising tags respect each choice and that the banner doesn't block the page. | Yes | Developer | Not started |  |
| QA-48 | Check cross-domain and payment tracking | If booking or checkout happens on another domain, test the full path and confirm the visit and conversion are recorded correctly. | No | Developer | Not started |  |
| QA-49 | Avoid sending personal data | Make sure analytics events and URLs don't include names, email addresses, phone numbers or form contents. | Yes | Developer | Not started |  |
| QA-50 | Record a baseline | Note the analytics property, the events being tracked and the launch date. Mark the launch date in analytics if the tool supports annotations. | No | Agency | Not started |  |

## Legal and content

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-51 | Publish legal pages | Confirm the privacy policy, terms, cookie notice and any refund or accessibility pages required for the project are linked in the footer and name the correct business. | Yes | Client | Not started | The client should confirm legal requirements with their own adviser. |
| QA-52 | Check consent and form notices | Confirm marketing checkboxes aren't pre-ticked where consent is required, and that forms collecting personal data link to the privacy policy. | Yes | Agency | Not started |  |
| QA-53 | Check licenses and permissions | Confirm fonts, stock photos, icons, videos and plugins are licensed for the client's use. Record which licenses need renewal. | No | Agency | Not started |  |
| QA-54 | Review final content | Replace placeholder text and images. Check business name, address, phone, opening hours, prices and copyright year with the client. | Yes | Client | Not started |  |
| QA-55 | Check favicon and sharing assets | Confirm the favicon, web app icon and default social image load on the live domain. | No | Developer | Not started |  |

## Redirect map

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-56 | Collect old URLs | For a redesign or migration, export URLs from the old sitemap, a crawl of the old site, Search Console and analytics. Include pages with backlinks or traffic and old PDF files. | Yes | Developer | Not started | Skip this section for a brand-new site with no old URLs, except the domain redirects. |
| QA-57 | Map every old URL | Fill in the redirect map below. Send each old URL to the closest matching new page. Use the homepage only when there's no relevant replacement. | Yes | Developer | Not started |  |
| QA-58 | Test domain variants | Check that HTTP, HTTPS, www and non-www versions all end at one preferred HTTPS domain with permanent redirects. | Yes | Developer | Not started |  |
| QA-59 | Test every redirect after launch | Run curl -sIL on each old URL. Confirm a permanent redirect (301 or 308), one hop to the final URL, and a final 200 response. Fix chains and loops. | Yes | Developer | Not started |  |
| QA-60 | Preserve email DNS records | Before changing DNS, compare MX, SPF, DKIM and DMARC records between the old and new DNS zones. Send and receive an email after the switch. | Yes | Developer | Not started |  |
| QA-61 | Update internal links | Change internal links so they point directly to the new URLs instead of going through redirects. | No | Developer | Not started |  |

## Launch and sign-off

| ID | Check | How to verify | Blocks launch | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| QA-62 | Repeat critical checks on production | Right after going live, repeat every Yes item in the Blocks launch column on the live domain. Clear CDN and site caches first. | Yes | Developer | Not started |  |
| QA-63 | Record open issues | List anything unresolved, who owns it and whether the client agreed to launch with it. | Yes | Agency | Not started |  |
| QA-64 | Get launch approval | Record the name of the person who approved launch and the date and time. | Yes | Client | Not started |  |

## Redirect map

| Old URL | New URL | Redirect type | Owner | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| https://old-example.com/about-us | https://example.com/about | 301 |  | Not started | Example row. Replace it. |
|  |  | 301 |  | Not started |  |
|  |  | 301 |  | Not started |  |

---

Optional: run the free [pre-launch website check](https://launchqa.io/tools/pre-launch-website-check?utm_source=github&utm_medium=referral&utm_campaign=templates) alongside this template. From [launchqa.io](https://launchqa.io/?utm_source=github&utm_medium=referral&utm_campaign=templates).
