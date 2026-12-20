# Cybersecurity Log Analyzer

A browser-based tool for analyzing security logs. It identifies suspicious activity, validates log entries, correlates events across multiple files, and generates downloadable reports.

## Features

### Tier 1 — Single Log Analysis
- Upload or paste a log file.
- Detect malformed or unparsable entries.
- Filter findings by severity and date range.
- Identify brute-force attempts, successful logins, unauthorized access, scans, exfiltration, warnings, and application errors.
- Display CVSS scores, MITRE ATT&CK mappings, and suggested remedies.
- Export findings as a CSV report.

### Tier 2 — Multiple Log Analysis
- Analyze several log files together.
- Correlate IP addresses and usernames across sources.
- Reconstruct time-ordered attack chains.
- Highlight reconnaissance, brute-force activity, account compromise, and exfiltration.
- Display consolidated findings and export a CSV report.

## Supported Log Formats

The parser recognizes:
- ISO-style timestamps: `2026-12-08 10:00:02`
- Linux syslog timestamps: `Dec 8 10:00:02`
- Apache timestamps: `[08/Dec/2026:10:00:02 +0000]`

## Usage

1. Open `Cyber Security Final Project.html` in a web browser.
2. Select **Tier 1** to analyze one log or **Tier 2** to correlate multiple logs.
3. Paste log text, upload `.log`/`.txt` files, or load the sample data.
4. Click **Analyze**, apply filters if needed, and optionally download the CSV report.

No installation or external server is required. All processing is performed locally in the browser.
