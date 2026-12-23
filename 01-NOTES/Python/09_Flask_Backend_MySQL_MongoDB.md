# Python Backend Engineering: Flask, REST, MySQL and MongoDB

## Backend architecture

A backend receives requests, authenticates the caller, validates input, authorizes the requested action, performs business logic, accesses databases/services, and returns a response. A simple architecture is:

```text
Browser/client -> HTTP reverse proxy -> Flask application
                                      |-> authentication/session layer
                                      |-> validation/business services
                                      |-> repository/data-access layer
                                      |-> MySQL or MongoDB
                                      |-> structured logs/metrics
```

Keep routes thin. Separate HTTP concerns, business logic and database access. A route decorator maps an HTTP method/path to a Python function; `Flask(__name__)` creates the application object and helps Flask locate resources. Development server mode is for local development only.

## REST methods and status codes

- GET: read a resource; do not mutate state.
- POST: create a resource or submit an action.
- PUT: replace a resource representation; intended to be idempotent.
- PATCH: partially update a resource.
- DELETE: request deletion; define soft/hard delete semantics.

Common statuses: 200 OK; 201 Created; 202 Accepted; 204 No Content; 400 Bad Request; 401 Unauthenticated; 403 Forbidden; 404 Not Found; 405 Method Not Allowed; 409 Conflict; 415 Unsupported Media Type; 422 Unprocessable Content; 429 Too Many Requests; 500 Internal Server Error; 503 Service Unavailable.

## Minimal Flask example

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get('/api/health')
def health():
    return jsonify(status='ok'), 200

@app.post('/api/items')
def create_item():
    if not request.is_json:
        return jsonify(error='application/json required'), 415
    data = request.get_json(silent=True)
    if not isinstance(data, dict):
        return jsonify(error='invalid JSON object'), 400
    name = data.get('name')
    if not isinstance(name, str) or not name.strip() or len(name) > 120:
        return jsonify(error='name must be a non-empty string up to 120 characters'), 422
    # Authenticate and authorize before writing in a real application.
    return jsonify(id=1, name=name.strip()), 201

if __name__ == '__main__':
    app.run(host='127.0.0.1', port=5000, debug=True)
```

`debug=True` must never be exposed to a network or production deployment. Production should use a production WSGI server, secure configuration, TLS/reverse proxy, error monitoring, process supervision and proper deployment isolation.

## MySQL connector concepts

A connector establishes a database connection, creates a cursor, executes parameterised statements and commits or rolls back transactions.

```python
import mysql.connector

connection = mysql.connector.connect(
    host='127.0.0.1',
    user='app_user',
    password='read-from-secret-manager',
    database='app_db',
    connection_timeout=5,
)
try:
    cursor = connection.cursor(dictionary=True)
    cursor.execute('SELECT id, name FROM items WHERE id = %s', (item_id,))
    row = cursor.fetchone()
finally:
    cursor.close()
    connection.close()
```

This is a minimal illustrative pattern; a production application should use connection pooling and reliable context management. Connector placeholders vary by driver. Never interpolate untrusted input into query strings. Do not run the app as a database superuser. Restrict the DB network listener to the application path and use TLS where appropriate.

## Transactions

A transaction groups operations so they commit or roll back together. Use explicit transaction boundaries for related writes. Catch errors, rollback on failure and avoid side effects that cannot be rolled back unless they use an outbox/idempotency design. Understand isolation levels, locks, deadlocks and retry safety.

## MongoDB and document databases

MongoDB stores BSON documents in collections. Documents can contain nested fields and arrays. Learn CRUD, indexes, aggregation pipeline, schema validation, replica sets, transactions, read/write concerns and backup/restore.

Security controls:
- Enable authentication and TLS.
- Bind only to required interfaces and restrict network access.
- Use per-application database users with least privilege.
- Do not accept arbitrary client-supplied query operators or filters.
- Validate document structure and field allowlists.
- Prevent tenant/user authorization bypass in every query.
- Keep audit logs and backups protected.

A common NoSQL injection risk occurs when raw user JSON is accepted as a query object. Build filters server-side from validated scalar values.

## Authentication and authorization

Authentication can use secure server-side sessions, OAuth/OIDC or short-lived bearer tokens. Authorization must validate authenticated subject, role, tenant, resource owner and action on the server for every request. A hidden frontend control is not an access control mechanism.

## Configuration and secrets

Use environment/config management or a secret manager; do not commit `.env` or credentials. Keep `.env.example` limited to names/placeholders. Rotate secrets if exposed. Separate development/test/production databases and credentials. Ensure debug endpoints and interactive debuggers are disabled in production.

## Security controls

Validate JSON schemas, content types, request lengths, pagination and file uploads. Add CSRF protection when cookie-authenticated browser requests can change state. Configure CORS narrowly. Use secure cookies, HSTS, CSP and other appropriate headers. Add rate limits, timeouts, database query limits and structured logs. Return generic errors to clients while logging safe diagnostic context.

## Testing

Test authentication absence/expiry, user A versus user B, tenant boundaries, over-posting, SQL/NoSQL injection, malformed JSON, unsupported content type, oversized payload, duplicate requests, rate limits, concurrent updates and database outage. Use synthetic data and local services.
