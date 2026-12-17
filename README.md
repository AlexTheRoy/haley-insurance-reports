# Haley Insurance Agency reports

Client reporting site for Haley Insurance Agency (GOAL account #685). Static HTML, no build step. Vercel deploys on push to `main`.

## Edition

Account review of December 17, 2026. GOAL data through Dec 16, 2026 (the last full day). Statuses from the Prospects list in GOAL and the status files through the Dec 17 list of quoted and sold leads.

## Pages

- `index.html`: hub. Story headline, new since the Oct 15 review, spend to sales, three things to know, what happens next, then the report cards.
- Campaign Reports
  - `Haley-Campaign-Overview-Since-Launch-12-17-26.html`: all campaigns since launch (Oct 28, 2025), a section on what is new since the Oct 15 review, and the recommendations.
  - `Haley-Home-Campaign-Performance-Since-Launch-12-17-26.html`: both Home campaigns (after hours and business hours), by source, month, status, ad channel and county, plus what we changed.
  - `Haley-Auto-Campaign-Performance-Since-Launch-12-17-26.html`: the December 2025 Auto test.
  - `Haley-Monthly-Sales-by-Source-12-17-26.html`: sales by month, source and ad channel (Aid).
  - `Haley-Source-ZIP-Sales-12-17-26.html`: sales by source, ad channel, county and ZIP, with `Haley-ZIP-Sales-12-17-26.csv`.
  - `Haley-Inbound-Call-Review-12-17-26.html`: inbound calls of Sep 18 to Dec 16, 2026, Calls at a Glance and Follow-Up List most recent first.
- Website & Research (Oct 15, 2026, unchanged)
  - `Haley-SEO-Audit-10-15-26.html`
  - `Haley-WA-Wildfire-Earthquake-Risk-10-15-26.html`
  - `Haley-WA-Demographic-Research-10-15-26.html`, with `Haley-WA-ZIP-Data-10-15-26.csv`

The four campaign pages of the Oct 15 edition were replaced. `vercel.json` redirects their old addresses to the Dec 17 pages.

## How the numbers are counted

- Leads, clicks, spend and calls are GOAL's counts by campaign, source and month.
- Quotes and sales come from the agency's status files, matched to GOAL leads by phone number. Each household is counted once, on the lead that carries its status. GOAL records 233 Quoted events; 8 are a second event for a household that came back through a later lead, so the site shows 225 households quoted. All 25 sales match GOAL's Sold events.
- Contacted comes from the status set in GOAL. Contacted, Quoted with Contact, Interested, Lost and Sold count as contacted. Attempted Contact and Quoted without Contact do not.
- Rates use Leads as the denominator.
- Each lead is traced to its Campaign Analysis ping for its traffic tier; the ad channel (Aid) comes from the lead record.
- Names on the Inbound Call Review are first name and last initial. No contact details are shown.
