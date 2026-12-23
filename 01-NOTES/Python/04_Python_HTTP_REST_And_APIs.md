# Python HTTP Clients, REST APIs and Web Service Fundamentals

## HTTP client concepts

HTTP clients send a method, URL, headers and optional body, then process status, headers and response content. The `requests` ecosystem is common; Python's standard library includes `urllib`. Always set timeouts and validate TLS certificates.

```python
import requests

response = requests.get(
    'https://httpbin.org/get',
    timeout=(3.05, 10),
    headers={'Accept': 'application/json'},
)
response.raise_for_status()
data = response.json()
```

Use this only for a service permitted by its terms. For a local service, use `http://127.0.0.1:<port>`.

## REST principles

REST is an architectural style, not a required JSON format. Common properties include resource-oriented URIs, stateless interactions, cache semantics and a uniform interface. HTTP methods have semantics; APIs should use them consistently. Versioning, pagination, filtering, errors and idempotency should be documented.

Typical resource pattern:

- `GET /users` lists permitted users.
- `GET /users/{id}` retrieves one permitted resource.
- `POST /users` creates a resource.
- `PUT /users/{id}` replaces a resource.
- `PATCH /users/{id}` changes selected fields.
- `DELETE /users/{id}` requests deletion.

The server must enforce object-level and function-level authorization on every request. Hiding a button in a frontend is not access control.

## Authentication and authorization

Authentication answers who is making the request; authorization answers what that identity may do. API credentials may be opaque tokens, OAuth access tokens, mTLS identities or session cookies. Validate token signature/issuer/audience/expiry and intended use. Avoid placing bearer tokens in URLs, logs or browser storage where accessible to scripts.

## API error handling

Use meaningful HTTP status codes, stable machine-readable error fields, correlation IDs and no stack traces/secrets in client responses. Apply request-size limits, content-type validation, schema validation, rate limits, timeouts and pagination caps.

## Pagination and reliability

Offset pagination is simple but can shift under changing data. Cursor pagination is often more stable. Retries should be used only when safe and bounded; retrying non-idempotent POST requests may duplicate effects unless an idempotency key is supported. Use exponential backoff with jitter and respect `Retry-After`.

## Flask example (local development only)

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get('/health')
def health():
    return jsonify(status='ok')

@app.post('/echo')
def echo():
    if not request.is_json:
        return jsonify(error='expected application/json'), 415
    payload = request.get_json(silent=True)
    if not isinstance(payload, dict):
        return jsonify(error='invalid JSON object'), 400
    return jsonify(received=payload), 200

if __name__ == '__main__':
    app.run(host='127.0.0.1', port=5000, debug=True)
```

Debug mode must never be exposed in production. Production deployment requires a production WSGI server, configuration management, authentication, authorization, CSRF protections where cookie-based browser sessions apply, logging, TLS termination, input validation and secure error handling.

## Databases

Use parameterised queries and least-privilege database accounts. Never assemble SQL with string concatenation from user input. Keep connection strings and credentials outside source control. Use transactions for multi-step changes and manage connection pools/timeouts.

## API testing

In a local or explicitly authorised lab, inspect request/response pairs using browser developer tools or Burp Community. Test authentication, object-level authorization, property-level authorization, method handling, input validation, rate limiting, error leakage, pagination boundaries, CORS, caching and mass assignment. Preserve minimal evidence and retest fixes.
