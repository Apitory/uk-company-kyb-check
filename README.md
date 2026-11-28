# How to run a KYB check on a UK company

You are about to onboard a UK business customer, extend trade credit, or sign a supplier — and you need to know the company is real, active, and who actually controls it. This guide shows the manual routes, where they grind, and the one-call route.

## The official ways, and their friction

Companies House data is public register data, and Companies House places no conditions on how register information is used. Getting a *complete check record* for a company is the work:

- The **Companies House website** is a one-company-at-a-time lookup. You can see a company's profile, then click through to officers, then to persons with significant control — three separate pages per company, and nothing you can feed into your own onboarding flow.
- The **official API** is free and complete, but a check means building it yourself: the profile endpoint, the officers endpoint, the PSC endpoint, joining them into one record, plus pacing against the 600-requests-per-5-minutes allowance.
- Third-party snapshots go stale — filings land on the register daily, and a snapshot from last month does not know about last week's dissolved company or yesterday's new director.

## The Actor way

The [UK Company KYB Check Actor](https://apify.com/apitory/uk-company-kyb-check) on Apify pulls the **full check record** live from the official Companies House API at run time. No pre-built index, no month-old snapshot, and **no invented data**: every field is the register entry as filed. If the register does not hold it, the record does not claim it.

Paste a list of company numbers and get back, per company, the complete register record — company profile, officers, and persons with significant control (PSC, the beneficial owners) — fetched from the register seconds before it lands in your dataset.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "companyNumbers": ["00445790"]
}
```

That runs the KYB flow exactly as a buyer runs it: one company number in, one full check record out. Officers and PSC are **on by default** — they are the check. Turn them off only if you need profile-only records ($0.0007).

No company numbers handy? The advanced-search filters (SIC codes, incorporation date range, status, type, name contains) build the list for you — e.g. *all active companies with SIC 47910 incorporated in the last year* — and every result still arrives as a full check record.

Per company you get the complete register record, not a teaser row: number, name, status (active, dissolved, liquidation, …), type, jurisdiction, incorporation and dissolution dates, registered office address, SIC codes, previous names — useful for spotting rebrands and phoenix patterns — accounts and confirmation-statement due dates with overdue flags, charges and insolvency-history flags, plus officers (name, role, appointed/resigned dates, occupation, nationality, month/year of birth, service address) and PSC (name, kind, natures of control such as ownership of shares 25–50%, notified/ceased dates, month/year of birth, nationality, address).

## Sample output

One real record from a live run — company number `00445790`, Tesco PLC, the KYB flow exactly as a buyer runs it; the complete record is in [`sample-output.json`](sample-output.json):

```json
{
  "companyNumber": "00445790",
  "companyName": "TESCO PLC",
  "companyStatus": "active",
  "companyType": "plc",
  "dateOfCreation": "1947-11-27",
  "sicCodes": ["47110"],
  "officersCount": 75,
  "pscCount": 0
}
```

The officers array in the full record carries all 75 officers. `personsWithSignificantControl` is empty because that is Tesco's real register position — a widely held listed PLC with no registrable PSC. An empty field is data: a KYB record that invented a "controller" for a company that has none would be worse than useless, so this Actor reports the register as filed — including when the truthful answer is "nobody controls this company".

## What people use it for

- **KYB / onboarding vendors** — verify UK business customers against the register before onboarding.
- **Risk and compliance teams** — run periodic re-checks on a company list and catch status or control changes.
- **Factoring, lending and trade credit** — check the counterparty before extending terms.
- **Supplier due diligence** — confirm the counterparty exists, is active, and who controls it.

## Pricing

| Event | Price |
|---|---|
| Actor start | $0.00005 per GB |
| Company Record (profile) | $0.0007 per company |
| Officers + PSC Included | $0.0003 per company |

A **full KYB record costs $0.001 per company — $1.00 per 1,000**. Profile-only records (officers and PSC off) cost $0.0007.

## Run it

**[UK Company KYB Check — Officers + PSC (Live) — Apify Store](https://apify.com/apitory/uk-company-kyb-check)**

Two things worth knowing, from the listing: the register contains **no email addresses, phone numbers, or websites** — this Actor does not invent them. And officer and PSC entries are personal data held on a public register: use them for KYB, due diligence, and company research; you are responsible for your own UK GDPR / PECR compliance, and this data must not be treated as a marketing contact list. Support: apitoryhq@gmail.com.

---

## More from Apitory

Same family, different cut:

- [UK Companies House — Full Records](https://github.com/Apitory/uk-companies-house) — run it on Apify: https://apify.com/apitory/uk-companies-house
- [UK New Companies Feed — New Incorporations (Live)](https://github.com/Apitory/uk-new-companies-feed) — run it on Apify: https://apify.com/apitory/uk-new-companies-feed

- [UK Companies by SIC Code — Industry Finder (Live)](https://github.com/Apitory/uk-companies-by-sic) — run it on Apify: https://apify.com/apitory/uk-companies-by-sic

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
