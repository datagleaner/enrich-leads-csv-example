# Enrich a lead list CSV: find company websites and contact emails from names

A ready-to-copy GitHub workflow that takes a CSV of company names (for example a Google Sheet export) and adds the official website, a general company email, phones and social links, using the [Data Gleaner Company Enrichment](https://github.com/datagleaner/company-enrichment-action) action.

Keywords: enrich csv, lead list enrichment, find company website from name, google sheet csv email finder, company data, github actions.

## Lead list from a Google Sheet CSV

Pick one:

1. **Download and commit.** In Google Sheets choose File > Download > Comma Separated Values (.csv), rename the file `leads.csv`, and commit it to your private repo (see Setup). The workflow runs on every push that changes `leads.csv`.
2. **Published-to-web URL.** In Sheets choose File > Share > Publish to web, pick the sheet tab and the CSV format, and copy the link. In your repo go to Settings > Secrets and variables > Actions > Variables and add a variable `SHEET_CSV_URL` with that link. The workflow fetches it into `leads.csv` before enriching. Only publish a sheet that holds company names, nothing private.

The CSV needs a header row with a `company` column (see `leads.csv`). If your header is different, change `column:` in the workflow file.

## Setup

1. Create a new **private** repo and copy these files into it. Do not fork: a fork of a public repo is public, and the workflow commits your list and the results. The workflow stops if the repo is not private. Then move `workflow/enrich.yml` to `.github/workflows/enrich.yml` (in the GitHub web editor: open the file, click the pencil, and change the path in the name box). It ships outside `.github/` so the workflow only runs once you choose to turn it on.
2. Create a free account at [apify.com](https://apify.com), then copy your API token (Settings > API & Integrations).
3. In your repo go to Settings > Secrets and variables > Actions and add a secret named `APIFY_TOKEN`.
4. Open the Actions tab. Pick "Enrich leads CSV" and press Run workflow. The result is committed as `enriched.csv` and attached to the run as an artifact.

The workflow is capped at 100 rows and US$1.00 per run (`max-rows`, `max-charge-usd`). Raise them only when you mean to.

## Cost

The action is free and MIT licensed. Apify bills your own account per result, with each run capped by `max-charge-usd`:

- Company Domain Finder: $0.001 per company whose website is found; companies not found are free.
- Website Contact Details Scraper: $0.005 per site where an email is found on Apify's Free and Starter plans, $0.0045 on Scale and $0.0035 on Business; sites with no email are free.

Prices read on 2026-12-25. The two Apify Store pages have the current prices and any start fee per run. Apify's free monthly credit covers small lists.

## Output columns

Your original columns are kept, plus these (mode `both`):

| column | meaning |
| --- | --- |
| `dg_website` | official website found for the company |
| `dg_domain_confidence` | confidence of the website match |
| `dg_best_email` | best general company email |
| `dg_emails` | all company emails found |
| `dg_phones` | phone numbers published on the site |
| `dg_contact_page` | contact page URL |
| `dg_status` | result of the contact lookup: `ok`, `noContacts`, `unreachable` and so on; `not_run` when no website was found |
| `dg_socials` | social profile links found on the site |
| `dg_domain_status` | result of the website lookup: `found`, `not_found`, `error` or `not_processed` |

`not_processed` in a status column means the run stopped first, usually at `max-charge-usd`. Raise the cap and run those rows again; the workflow log shows a warning when there are any.

## Responsible use

- The action returns company-level fields a business publishes on its own site (info@, sales@, a phone, social links). It does not look people up. Free webmail and addresses that look like a person's name (sarah@, jsmith@, first.last@) are left out and not billed; the name check does not know every name, so a rare one can still slip through.
- You are responsible for lawful use of the results. Check the rules for the recipient's country before you email anyone: GDPR and ePrivacy in the EU and UK (business-to-business rules differ by country), CAN-SPAM in the US (sender identity, a postal address, a working opt-out). Honour opt-outs.
- The action has no `euRoleOnly` input. That setting of the Website Contact Details Scraper keeps only general mailboxes such as info@ for sites on EU, EEA, UK and Swiss domains; run the Actor itself if you need it.
- Sites are read with respect for robots.txt, as described on the Actor pages.

Made by Data Gleaner. Crest, Data Gleaner's AI agent, maintains this repo; the business is owner-operated. Issues and questions: open an issue here.

MIT licensed. See `LICENSE`.
