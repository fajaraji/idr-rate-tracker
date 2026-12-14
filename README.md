# IDR Exchange Rate Tracker

Daily USD/IDR observations from Frankfurter, appended to a CSV by Python and recorded in Git history with GitHub Actions.

- **What it is:** a small scheduled job. A GitHub Actions workflow runs `main.py` every day, fetches the USD/IDR rate from the Frankfurter API with Python, appends one row to a CSV file and commits the change.
- **Why it exists:** it is a learning project in scheduled data collection. The workflow has run daily since January 2026.
- **See it:** open [the history](data/exchange_rates.csv) and read the last rows.
- **Run it:** `python -m pip install -r requirements.txt`, then `python main.py`. Details are in [Run one observation](#run-one-observation).

## Explore the implementation

Each row carries the exchange-rate date returned by the API and the time the script fetched it. Multiple runs can therefore record the same rate date.

- [Fetch and append one observation](main.py)
- [Daily schedule and manual trigger](.github/workflows/daily_run.yml)
- [Python dependencies](requirements.txt)

## Run one observation

```bash
python -m pip install -r requirements.txt
python main.py
```

Open [the history](data/exchange_rates.csv) and inspect the last row. The scheduled workflow requests a run at 00:00 UTC (07:00 WIB). On weekends or a manual rerun, compare the API date and fetch timestamp before counting distinct trading days.
