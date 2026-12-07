# US Baskin Robbins Franchise Store Locations CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Retail Chain Store Locations v2 Directory** (521,648 total rows across US multi unit retail chain store and franchise location lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Baskin Robbins Franchise Store Locations"
```

## Sample Schema

Columns: `brand_label`, `sector_label`, `cat_label`, `city`, `state_name`, `region_label`, `hours_label`, `wikidata_id`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-chain-store-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
