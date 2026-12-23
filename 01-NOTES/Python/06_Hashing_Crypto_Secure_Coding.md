# Python Hashing, Cryptography and Secure Coding

## 1. Hashing vs encryption

A cryptographic hash maps input to a fixed-size digest. It is designed to be one-way and collision-resistant for suitable algorithms. Encryption is reversible with the appropriate key. Do not confuse the two.

```python
import hashlib
from pathlib import Path

path = Path("sample.txt")
digest = hashlib.sha256(path.read_bytes()).hexdigest()
print(digest)
```

A hash helps only if the expected digest comes from a trusted source. An attacker who replaces both file and digest defeats a simple comparison.

## 2. Password storage

Never store passwords in plaintext or use a fast general-purpose hash such as SHA-256 alone for password storage. Use a dedicated password-hashing scheme designed to resist guessing (Argon2id, scrypt, bcrypt or PBKDF2 with appropriate parameters) through a maintained library/framework. Use a unique salt per password and add MFA where appropriate.

## 3. Secure randomness

Use `secrets` for security-sensitive random tokens. Do not use `random` for passwords, session IDs or cryptographic keys.

```python
import secrets
api_token = secrets.token_urlsafe(32)
# Never paste generated secrets into public notes or source control.
```

## 4. Encryption and TLS

Use maintained cryptographic libraries and standard protocols. Do not invent algorithms, reuse nonces/IVs incorrectly, hard-code keys or disable certificate verification. Learn symmetric encryption, public-key cryptography, signatures, key exchange, certificates and key lifecycle conceptually.

## 5. Secure coding principles

- Validate input with allow-lists and domain-specific parsers.
- Encode output for its destination context.
- Use parameterised SQL queries.
- Keep dependencies updated and review them.
- Protect secrets using environment/secret management.
- Apply least privilege.
- Avoid unsafe deserialisation.
- Handle errors without exposing secrets or stack traces to users.
- Test edge cases and malformed input.

## Resources

- [Python hashlib](https://docs.python.org/3/library/hashlib.html)
- [Python secrets](https://docs.python.org/3/library/secrets.html)
- [Python ssl](https://docs.python.org/3/library/ssl.html)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [Cryptography library](https://cryptography.io/en/latest/)
