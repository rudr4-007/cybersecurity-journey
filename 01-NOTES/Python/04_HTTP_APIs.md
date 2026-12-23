# Python HTTP, REST APIs and Web Communication

## 1. HTTP client basics

Python's standard library provides `urllib`; third-party `requests` is popular for convenient HTTP clients. Learn timeouts, TLS verification, status codes, headers, redirects, cookies and JSON bodies.

```python
from urllib.request import Request, urlopen

request = Request("https://example.com", headers={"User-Agent": "StudyClient/1.0"})
with urlopen(request, timeout=5) as response:
    print(response.status)
    print(response.headers.get("Content-Type"))
```

Do not disable TLS certificate verification to silence errors. Fix the trust/configuration issue instead.

## 2. REST API concepts

- Resource: an entity exposed by an API, often identified by a URI.
- Method: GET, POST, PUT, PATCH, DELETE, etc.
- Status: result of the request.
- Headers: metadata and authentication context.
- JSON: common request/response representation.
- Pagination: results returned in pages.
- Rate limits: APIs restrict request frequency.
- Idempotency: repeated requests with the same intended effect (method/API semantics matter).

## 3. Authentication

APIs may use API keys, HTTP Basic (only over TLS), bearer tokens, OAuth 2.0 or mutual TLS. Never hard-code API keys or publish them in Git. Use environment variables or a secret manager. Keep token scope and lifetime limited.

## 4. API error handling

Handle timeouts, connection failures, non-success status codes, invalid JSON, rate limits (`429`) and server errors. Use bounded retries with backoff for retryable operations; do not retry non-idempotent operations blindly.

## 5. API security topics

Study object-level/function-level authorisation, excessive data exposure, mass assignment, broken authentication, rate limiting, resource consumption, API inventory/versioning and unsafe consumption of third-party APIs. A valid login does not mean a user may access every object or operation.

## Resources

- [MDN HTTP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Python urllib](https://docs.python.org/3/library/urllib.html)
- [Requests documentation](https://requests.readthedocs.io/en/latest/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [PortSwigger Academy — API testing](https://portswigger.net/web-security/api-testing)
