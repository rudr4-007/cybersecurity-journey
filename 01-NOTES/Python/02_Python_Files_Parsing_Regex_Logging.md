# Python File Handling, Structured Data, Regex and Logging

## Text versus binary

Text represents characters and requires an encoding such as UTF-8. Binary data is bytes and must not be decoded without knowing the format/encoding. Always specify encoding when opening text files in portable code.

```python
from pathlib import Path

path = Path('events.log')
with path.open('r', encoding='utf-8', errors='replace') as handle:
    for line_number, line in enumerate(handle, 1):
        if 'ERROR' in line:
            print(line_number, line.rstrip())
```

For binary:

```python
with Path('capture.bin').open('rb') as f:
    header = f.read(16)
```

Use streaming for large files. Avoid reading unbounded files fully into memory. Check size, type, ownership and expected format. A filename extension does not prove the file's content.

## Structured formats

Use `json` for JSON, `csv` for delimited files, `configparser` for INI-like data, `tomllib` for TOML (Python 3.11+) and XML libraries with safe parser settings for XML. Validate schemas and expected fields. Do not parse CSV with `split(',')`; quoted fields can contain commas and escaped quotes.

```python
import csv
with open('users.csv', newline='', encoding='utf-8') as f:
    for row in csv.DictReader(f):
        print(row.get('username'))
```

## Regular expressions

Python's `re` supports literals, character classes, anchors, groups, alternation, quantifiers and flags. Use raw strings (`r'...'`) to reduce escaping. Prefer compiled expressions for repeated use. Greedy quantifiers can overmatch; anchors (`^`, `$`) and boundaries (`\b`) help scope. Catastrophic backtracking can create ReDoS; avoid nested ambiguous repetition on untrusted input.

```python
import re
IP_CANDIDATE = re.compile(r'\b(?:\d{1,3}\.){3}\d{1,3}\b')
for match in IP_CANDIDATE.finditer(text):
    candidate = match.group()
    # Regex only finds candidates; validate semantics with ipaddress.
```

For IP parsing, use `ipaddress.ip_address()` instead of treating a regex match as a valid address.

## Logging

Use the `logging` module instead of scattered `print()` calls. Levels: DEBUG, INFO, WARNING, ERROR, CRITICAL. Logs should include timestamps, severity, module, event ID and relevant context. Avoid secrets, passwords, session IDs, access tokens, private keys and unnecessary personal data.

```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s %(levelname)s %(name)s %(message)s',
)
logger = logging.getLogger(__name__)
logger.info('Processed %d records', count)
```

Use structured logging (JSON) for machine processing. Configure rotation/retention centrally in production. Beware of log injection: normalise or encode attacker-controlled newline/control characters before recording them.

## Hashing and file integrity

```python
import hashlib

def sha256_file(path: str) -> str:
    digest = hashlib.sha256()
    with open(path, 'rb') as f:
        for block in iter(lambda: f.read(1024 * 1024), b''):
            digest.update(block)
    return digest.hexdigest()
```

Hashes identify byte content; HMAC or digital signatures authenticate data when keys/trust are sound. Store baseline hashes securely. A mutable local manifest alone can be replaced by an attacker.

## Defensive parser design

Set size limits; reject unexpected encodings; validate field ranges; handle malformed data; use timeouts for streaming sources; avoid unsafe deserialisation; and keep a clear distinction between parse errors, validation errors and system errors. Preserve source provenance for forensic workflows.
