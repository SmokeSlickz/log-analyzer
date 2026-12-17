```text
 _                 _                      _                    
| | ___   __ _    / \   _ __   __ _ _   _| |_   _____ _ __ ___ 
| |/ _ \ / _` |  / _ \ | '_ \ / _` | | | | \ \ / / _ \ '__/ __|
| | (_) | (_| | / ___ \| | | | (_| | |_| | |\ V /  __/ |  \__ \
|_|\___/ \__, |/_/   \_\_| |_|\__,_|\__, |_| \_/ \___|_|  |___/
         |___/                      |___/                       
```

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/deps-Standard%20Library%20Only-009688?style=flat)](#quick-start)
[![Focus](https://img.shields.io/badge/focus-Log%20Parsing%20%7C%20Synthetic%20Logs-8B5CF6?style=flat)](#what-it-includes)
[![Repo](https://img.shields.io/badge/GitHub-SmokeSlickz%2Flog--analyzer-4457E8?style=flat&logo=github)](https://github.com/SmokeSlickz/log-analyzer)

> A compact Python utility set for generating synthetic HTTP access logs and analyzing log files for per-IP request volume, HTTP `4xx`/`5xx` error counts, and high-request or high-error source IPs.

## Why log analysis & synthetic data matter

Web access logs carry valuable operational and security signals—such as spikes in requests from a single client or repeated `403`/`404`/`500` responses—that get lost when reading raw lines by hand. Having both a parser (`log_king.py`) and a log generator (`log_gen.py`) lets you test parsing logic and threshold behavior against repeatable or randomized log data.

**log-analyzer** keeps parsing, generation, and sample log data self-contained using only the Python standard library.

## What it includes

**Log Analyzer (`log_king.py` — `LogFileAnalyzer`)**
- **`parse_log()`:** Reads the target log file line by line and passes each entry to `analyze_line(line)`.
- **`analyze_line(line)`:** Matches log lines against a regex capturing `ip`, `date`, `method`, `url`, `status`, and `size`, increments `ip_requests[ip]`, increments `error_requests[ip]` when `status >= 400`, and adds `ip` to `suspicious_ips` if `ip_requests[ip] > 100` or `error_requests[ip] > 10`.
- **`report()`:** Prints total requests by IP, error requests by IP, and suspicious IPs.

**Synthetic Log Generator (`log_gen.py`)**
- **`generate_log_entry(ip)`:** Builds a formatted log entry using random HTTP methods, sample paths, status codes (`200`, `404`, `500`, `301`, `403`), response sizes (`100`–`5000`), and timestamps within the last 30 days.
- **`generate_access_log(num_entries)`:** Writes `num_entries` (default `100`) generated lines to the configured log path.

**Sample Log (`access.log`)**
- Provides 100 pre-generated HTTP access log entries so you can test immediately.

## Quick Start

Clone or download the repository, update the `access.log` path in `log_gen.py` and `log_king.py` as needed, and run the scripts with Python (no external dependencies required):

```bash
git clone [https://github.com/SmokeSlickz/log-analyzer.git](https://github.com/SmokeSlickz/log-analyzer.git)
cd log-analyzer
python log_gen.py
python log_king.py
```

## Usage

1. Update the log file path (`C:\your_path\access.log`) in `log_gen.py` and `log_king.py` to match your local path (such as `./access.log`).
2. Run `log_gen.py` to generate synthetic log lines, or use the included `access.log`.
3. Run `log_king.py` to parse the log file and print the request, error, and suspicious IP report.

## Honest Limitations

- **Hardcoded paths:** Both scripts currently reference `r'C:\your_path\access.log'`; adjust the path before running in your environment.
- **Cumulative thresholds without time windows:** `> 100` total requests or `> 10` errors triggers on cumulative counts across the entire file rather than rate per minute/hour.
- **Strict line format & no malformed-line error summary:** Lines that do not match the expected regex format are silently skipped rather than logged to a separate warning counter.

## Project Layout

```text
log-analyzer/
├── log_king.py    # LogFileAnalyzer class and CLI entry point
├── log_gen.py     # Synthetic access log generator
├── access.log     # Sample access log dataset (100 entries)
└── README.md
```

## Source

Browse the files in [`log-analyzer`](https://github.com/SmokeSlickz/log-analyzer): [`log_king.py`](https://github.com/SmokeSlickz/log-analyzer/blob/main/log_king.py), [`log_gen.py`](https://github.com/SmokeSlickz/log-analyzer/blob/main/log_gen.py), and [`access.log`](https://github.com/SmokeSlickz/log-analyzer/blob/main/access.log).
