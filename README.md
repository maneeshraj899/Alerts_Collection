# Alerts_Collection

Weekly alert report scripts live in [weekly_alert_collection/](weekly_alert_collection/).

- `weekly_report.py` queries Elasticsearch with an API key (used by CI).
- `kibana_sso_report.py` opens Kibana in Microsoft Edge so you can log in through SSO, then pulls the same data through the Kibana session.

## Prerequisites (local machine)

- Python 3.12 (the version CI uses)
- Microsoft Edge installed (the SSO script uses `channel="msedge"`)
- A display. The SSO script opens a visible browser window.
- For `weekly_report.py`: an Elasticsearch API key with read access to `alertmanager*`
- For `kibana_sso_report.py`: access to the Kibana space `dsg-org`, with your IP allowed by the Elastic traffic filter

## Install

Windows Command Prompt (CMD):

```bat
cd weekly_alert_collection
py -3.12 -m venv .venv
.venv\Scripts\activate
pip install pandas requests openpyxl playwright
```

macOS/Linux:

```bash
cd weekly_alert_collection
python3.12 -m venv .venv
source .venv/bin/activate
pip install pandas requests openpyxl playwright
```

No Playwright browser download is needed for the SSO script, since it uses your installed Edge. If Edge is not found, run `python -m playwright install msedge`.

## Run

Run from `weekly_alert_collection/` with the venv activated, because `kibana_sso_report.py` imports `weekly_report`.

**Kibana SSO report (recommended, no API key needed)**, Windows CMD:

```bat
python kibana_sso_report.py
python kibana_sso_report.py --start 2026-12-14 --end 2026-12-20
python kibana_sso_report.py --start "2026-12-14 08:00" --end "2026-12-14 17:30"
```

On macOS/Linux, use the same commands in bash. A browser window opens. Complete the SSO login. The script waits up to 5 minutes for Kibana to load. The login is saved in `%USERPROFILE%\.kibana_sso_profile` (Windows) or `~/.kibana_sso_profile`, so later runs may skip the prompt. The report is saved to your `Downloads` folder unless you pass `--out <folder>`.

Dates are Eastern time. A date-only `--end` includes that whole day.

**Elasticsearch API key report** (used by CI; defaults to the previous Monday to Sunday):

```bash
# Windows PowerShell
$env:ELASTIC_API_KEY = "<your-api-key>"
python weekly_report.py --force

# macOS/Linux
export ELASTIC_API_KEY="<your-api-key>"
python weekly_report.py --force
```

Optional environment variables: `ES_URL` (override the Elasticsearch URL) and `OUT_DIR` (output folder, default `output`). `--force` skips the Monday-only check.

**Kibana SSO report:**

```bash
python kibana_sso_report.py                                   # previous Mon-Sun (Eastern)
python kibana_sso_report.py --start 2026-12-14 --end 2026-12-20
python kibana_sso_report.py --start "2026-12-14 08:00" --end "2026-12-14 17:30"
```

A browser window opens. Complete the SSO login. The script waits up to 5 minutes for Kibana to load. The login is saved in `~/.kibana_sso_profile`, so later runs may skip the prompt.

Dates are Eastern time. A date-only `--end` includes that whole day.

## Output

Excel reports are written to `output/` (git-ignored).

## Troubleshooting

- **`msedge` not found:** install Microsoft Edge, or run `python -m playwright install msedge`.
- **`Missing X server or $DISPLAY`:** you are on a machine without a display (for example a Codespace). Run the SSO script on a desktop machine.
- **`403 Forbidden due to traffic filtering`:** your IP is not on the Elastic allowlist. Ask your Elastic admin to add it.
- **`KeyError: 'ELASTIC_API_KEY'`:** set the environment variable before running `weekly_report.py`.