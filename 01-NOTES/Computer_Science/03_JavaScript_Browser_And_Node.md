# JavaScript, Browser Security, DOM and Node.js

## Runtime model

JavaScript runs in browser engines and server-side runtimes such as Node.js. It is dynamically typed and prototype-based. The browser provides DOM, storage, networking, workers and security boundaries. Node.js provides filesystem, process, networking and server APIs. Browser and Node environments have different global objects and permission models.

## Language fundamentals

Understand primitive types, objects, arrays, functions, closures, prototypes, classes, modules, destructuring, spread/rest, promises, `async`/`await`, exceptions and strict mode. `==` performs coercive comparison; `===` avoids many conversion surprises. `null` and `undefined` are distinct. Avoid relying on implicit coercion at trust boundaries.

## Event loop and async work

JavaScript commonly uses an event loop. Promise microtasks and task queues affect execution order. `async` functions return Promises. An uncaught rejection may cause failures. Use `try/catch` around awaited operations and handle cancellation/timeouts when relevant. Do not block the event loop with CPU-heavy work in a server.

## DOM

The Document Object Model represents page structure. `querySelector`, event listeners and DOM properties are common interfaces. Assigning untrusted strings to `innerHTML` can create cross-site scripting. Prefer `textContent`, safe DOM methods and context-aware sanitisation for rich HTML. Client-side validation improves experience but server-side validation and authorisation remain mandatory.

## Browser origin and storage

An origin is scheme + host + port. Same-Origin Policy constrains cross-origin reads. CORS allows selected cross-origin access. Cookies, localStorage, sessionStorage, IndexedDB, Cache Storage and service workers have different lifecycle and security properties. Tokens stored in JavaScript-readable storage may be exposed by XSS; HttpOnly cookies reduce script access but introduce CSRF considerations.

## Content Security Policy

CSP lets a server define permitted sources and execution rules. A nonce/hash-based policy can reduce script injection impact. Avoid broad `unsafe-inline`/`unsafe-eval` where possible. CSP is defence in depth, not a replacement for output encoding and safe DOM use.

## Node.js security

Common risks include command injection via child processes, path traversal, unsafe deserialisation, prototype pollution, insecure dependency supply chain, SSRF, exposed debug endpoints and weak secrets. Prefer `execFile`/argument arrays over shell strings, resolve file paths within allowed roots, validate input and audit dependencies.

## Example: safely displaying text

```javascript
const output = document.querySelector('#result');
output.textContent = untrustedValue; // text, not parsed HTML
```

## Secure development checklist

- Validate server-side input and enforce object/property/function authorisation.
- Use context-aware output encoding.
- Protect sessions and CSRF boundaries.
- Configure CSP, CORS, cookie flags and TLS deliberately.
- Avoid secrets in client bundles, source maps and local storage.
- Keep npm dependencies locked, reviewed and updated.
- Avoid dynamic code execution and unsafe HTML sinks.
- Apply security headers and test realistic browser flows.
