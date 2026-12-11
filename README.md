# SEC Schedule 13D/13G ownership stakes

Every Schedule 13D and 13G filing from the daily SEC EDGAR scan, one row per filing, with each reporting person listed: percent of class, shares, voting and dispositive power, the 13D's stated purpose (Item 4, first 2,000 characters) with flags such as board or proxy intent, and links to the filing on sec.gov. `isActivist` marks an original 13D.

**Source:** public filings on SEC EDGAR (sec.gov), parsed from the SEC's own documents.

This repository is a README only. It contains no data files.

## Links

- **Dataset page** (schema.org Dataset metadata): https://johnveds15-sec-dataset-schema.static.hf.space/sec-13d-13g-ownership-stakes.html?utm_source=github&utm_medium=readme&utm_campaign=sec-dataset-page-readme
- **Dataset card** (data files, field table, sample output, Excel import recipe): https://huggingface.co/datasets/JohnVeds15/sec-13d-13g-ownership-stakes?utm_source=github&utm_medium=readme&utm_campaign=sec-13d-13g-readme
- **Apify actor** (runs the scan on demand; default input `lookbackDays` 3, `maxFilings` 150): https://apify.com/johnveds15/sec-13d-13g-ownership-stakes?utm_source=github&utm_medium=readme&utm_campaign=sec-13d-13g-readme
