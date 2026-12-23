# Python File Handling, Regex, CSV/JSON and Logging

## 1. File paths

Use `pathlib` instead of manually concatenating path strings.

```python
from pathlib import Path

path = Path("data") / "sample.log"
if path.is_file():
    text = path.read_text(encoding="utf-8", errors="replace")
```

For large files, stream line by line instead of loading everything into memory.

## 2. CSV and JSON

```python
import csv
import json
from pathlib import Path

with Path("events.csv").open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        print(row.get("event_type"))

record = {"event": "login_failure", "count": 3}
Path("report.json").write_text(json.dumps(record, indent=2), encoding="utf-8")
```

Use `csv` for CSV because quoted fields may contain commas/newlines. Do not parse JSON with regex; use `json`.

## 3. Regular expressions

Regex identifies patterns in logs, but it is not a full parser for every format.

```python
import re
pattern = re.compile(r"\b\d{1,3}(?:\.\d{1,3}){3}\b")
for match in pattern.finditer("Client 192.0.2.10 sent a request"):
    print(match.group())
```

This finds IPv4-like strings but does not validate every octet; use `ipaddress.ip_address()` for semantic validation. Learn character classes, quantifiers, groups, anchors, alternation, escaping and greedy vs lazy matching. Be mindful of catastrophic backtracking on untrusted large input.

## 4. Logging

Use `logging` instead of `print` for application diagnostics.

```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
logger = logging.getLogger("labtool")
logger.info("Started analysis")
logger.warning("Sample record missing source field")
```

Never log passwords, access tokens, session cookies, private keys or unnecessary personal data. Consider log rotation and access controls for long-running tools.

## 5. Errors and defensive parsing

Expect malformed files, missing keys, invalid encodings, permission errors and partial records. Catch specific exceptions; do not hide all errors with bare `except:`. Validate data before using it.

## Practice

Write a parser for fictional logs. Count event categories, validate IPs with `ipaddress`, output a JSON summary, and handle malformed lines safely.

## Resources

- [Python pathlib](https://docs.python.org/3/library/pathlib.html)
- [Python csv](https://docs.python.org/3/library/csv.html)
- [Python json](https://docs.python.org/3/library/json.html)
- [Python re](https://docs.python.org/3/library/re.html)
- [Python logging](https://docs.python.org/3/library/logging.html)
