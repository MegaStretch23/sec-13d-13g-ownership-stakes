# SEC Schedule 13D/13G ownership stakes: free 20-row sample and data-quality profile

Every Schedule 13D and 13G filing from the daily SEC EDGAR scan, one row per filing, with each reporting person listed: percent of class, shares, voting and dispositive power, the 13D's stated purpose (Item 4, first 2,000 characters) with flags such as board or proxy intent, and links to the filing on sec.gov. `isActivist` marks an original 13D.

**Source:** public filings on SEC EDGAR (sec.gov), parsed from the SEC's own documents.

## Free sample

- [`data/sample20.csv`](data/sample20.csv): 20 rows, the first 20 rows of the dated file `2026-12-12.jsonl` (scan date 2026-12-12), all 27 columns, CSV.
- Raw file: https://raw.githubusercontent.com/MegaStretch23/sec-13d-13g-ownership-stakes/main/data/sample20.csv

## Data-quality profile

Build date: **2026-12-12**. Source: the dated file `2026-12-12.jsonl` (scan date 2026-12-12). Every figure below is counted from that file by a script, not estimated.

- **Row count:** 65
- **Columns:** 27
- **filedDate range:** 2026-11-16 to 2026-12-11
- **eventDate range:** 2026-02-13 to 2026-12-11
- **Duplicate accession count:** 0 (65 distinct accessions)

Null rate per column (null = key absent, `null`, empty string or empty list):

| column | null rows | null rate |
| --- | ---: | ---: |
| `accession` | 0 | 0.0% |
| `cusip` | 0 | 0.0% |
| `eventDate` | 1 | 1.5% |
| `filedDate` | 0 | 0.0% |
| `filerCik` | 0 | 0.0% |
| `filerName` | 0 | 0.0% |
| `filingIndexUrl` | 0 | 0.0% |
| `form` | 0 | 0.0% |
| `isActivist` | 0 | 0.0% |
| `isAmendment` | 0 | 0.0% |
| `issuerCik` | 0 | 0.0% |
| `issuerName` | 0 | 0.0% |
| `lagDays` | 1 | 1.5% |
| `maxAggregateShares` | 0 | 0.0% |
| `maxPercentOfClass` | 0 | 0.0% |
| `personCount` | 0 | 0.0% |
| `previouslyFiledFlag` | 33 | 50.8% |
| `primaryDocUrl` | 0 | 0.0% |
| `purposeFlags` | 45 | 69.2% |
| `purposeOfTransaction` | 38 | 58.5% |
| `reportingPersons` | 0 | 0.0% |
| `scanEndDate` | 0 | 0.0% |
| `schedule` | 0 | 0.0% |
| `securityClass` | 0 | 0.0% |
| `sourceOfFunds` | 38 | 58.5% |
| `tickers` | 5 | 7.7% |
| `type` | 0 | 0.0% |

## Full download

The full filings download (8-K, 13D/13G ownership stakes and insider buying, CSV + JSONL) is sold through a Gumroad checkout: **$19** at the live price read on 2026-12-12.

- Checkout: [SEC EDGAR filings download](https://gumroad.com/l/sergf?ref=hf&utm_source=huggingface&utm_medium=dataset&utm_campaign=sec-bundle-sec-13d-13g-ownership-stakes&operator=products)

## Links

- **Dataset page** (schema.org Dataset metadata): https://johnveds15-sec-dataset-schema.static.hf.space/sec-13d-13g-ownership-stakes.html?utm_source=github&utm_medium=readme&utm_campaign=sec-dataset-page-readme
- **Dataset card** (data files and field table): https://huggingface.co/datasets/JohnVeds15/sec-13d-13g-ownership-stakes?utm_source=github&utm_medium=readme&utm_campaign=sec-13d-13g-readme
- **Apify actor** (runs the scan on demand; default input `lookbackDays` 3, `maxFilings` 150): https://apify.com/johnveds15/sec-13d-13g-ownership-stakes?utm_source=hf&utm_medium=dataset&utm_campaign=sec-13d-13g-ownership-stakes
