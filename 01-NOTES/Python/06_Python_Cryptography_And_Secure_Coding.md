# Python Cryptography APIs and Secure Coding

## Rule zero: do not invent cryptography

Use maintained, reviewed libraries and standardised constructions. Do not write custom encryption, hash algorithms, random generators, key exchange or signature schemes. Correct algorithm use includes key generation, nonce/IV discipline, authentication, versioning, storage, rotation and failure handling.

## Hashes and HMAC

A cryptographic hash maps arbitrary data to a fixed-size digest and should resist preimage, second-preimage and collision attacks. SHA-256/SHA-3 are general-purpose hash families. Hashes alone do not authenticate a message. HMAC combines a secret key and hash to provide message authentication.

```python
import hashlib
import hmac

message = b'example payload'
key = b'load from a proper secret manager'
tag = hmac.new(key, message, hashlib.sha256).digest()
valid = hmac.compare_digest(tag, hmac.new(key, message, hashlib.sha256).digest())
```

Never hard-code the example key in real software. Compare secret-derived MACs with a constant-time comparison function where available.

## Password storage

Passwords should be stored with a unique random salt and a password-hashing/KDF function designed to be expensive, such as Argon2id, scrypt or an appropriately configured bcrypt/PBKDF2 deployment. Do not store plaintext passwords or use a fast general hash like SHA-256 directly. Parameters must be tuned to current hardware and policy. Support rehashing when parameters change.

## Randomness

Use `secrets` or OS cryptographic random sources for tokens, salts and keys. The `random` module is for simulation, not security-sensitive values.

```python
import secrets
reset_token = secrets.token_urlsafe(32)
```

Tokens need expiry, scope, single-use semantics where appropriate, secure storage and revocation. A long token without lifecycle controls is still a risk.

## Encryption and signatures

Symmetric authenticated encryption (e.g. AES-GCM or ChaCha20-Poly1305) provides confidentiality and integrity. Nonces must not be reused with a given key for algorithms that require uniqueness. Public-key cryptography supports key exchange, signatures and encryption, but designs should use standard protocols and correct padding/validation. Digital signatures authenticate data origin/integrity relative to a trusted public key; they do not encrypt content.

## TLS

Use TLS with certificate and hostname validation. In Python, create an SSL context using system trust defaults or a managed trust store. Never disable verification because a certificate failed. Investigate certificate chain, name, expiry, time, proxy and CA installation.

## Secure coding checklist

- Validate type, length, syntax, range and semantics at trust boundaries.
- Parameterise database queries.
- Escape output for its destination context.
- Use safe subprocess argument arrays.
- Avoid unsafe deserialisation (`pickle` is executable object reconstruction).
- Set network, database and subprocess timeouts.
- Bound memory, file size, recursion and concurrency.
- Use least-privilege identities and secret managers.
- Keep dependencies pinned and reviewed.
- Log security events without recording passwords, tokens, private data or secret payloads.
- Write tests for invalid and adversarial inputs.
