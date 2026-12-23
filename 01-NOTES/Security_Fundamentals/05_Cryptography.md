# Cryptography Fundamentals

## 1. Goals

Cryptography can provide confidentiality, integrity, authentication and key establishment. It is easy to use incorrectly; prefer vetted protocols and maintained libraries rather than designing your own algorithms.

## 2. Symmetric encryption

The same secret key encrypts and decrypts data. Examples include AES and ChaCha20. Authenticated encryption (AEAD), such as AES-GCM or ChaCha20-Poly1305, provides confidentiality and integrity together. Nonce/IV requirements are critical; reusing a nonce in a mode that forbids reuse can catastrophically weaken security.

## 3. Asymmetric cryptography

Public/private key pairs support digital signatures, key exchange and some encryption schemes. The private key must remain secret. Public-key cryptography is often used to authenticate or establish a shared symmetric key rather than encrypt large data directly.

## 4. Hashes and MACs

- Hash: fixed-length digest; useful for integrity fingerprints.
- HMAC: keyed message authentication code built using a hash function.
- Digital signature: private-key signing, public-key verification.
- Password hashing: slow, salted algorithm designed to resist guessing.

SHA-256 is a general-purpose cryptographic hash; it is not a password-storage algorithm on its own. MD5 and SHA-1 should not be used for modern collision-resistant security applications.

## 5. PKI and certificates

A public-key infrastructure uses certificates and trust anchors to bind identities to public keys. Validate certificate chain, hostname, validity, key usage and revocation policy as appropriate. Do not bypass TLS certificate validation failures.

## 6. Common mistakes

Rolling your own encryption; hard-coding keys; reusing nonces/IVs incorrectly; using non-cryptographic PRNGs for keys; confusing encoding with encryption (Base64 is encoding); storing passwords with fast hashes; failing to rotate/revoke compromised keys.

## 7. Study topics

Entropy, randomness, modular arithmetic, prime numbers, finite groups, symmetric ciphers, public-key cryptography, Diffie-Hellman, signatures, hash functions, MACs, certificates, TLS, key derivation, key storage and crypto agility.

## Resources

- [CryptoHack](https://cryptohack.org/)
- [Cryptopals Challenges](https://cryptopals.com/)
- [NIST Cryptographic Standards](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [Python cryptography library](https://cryptography.io/en/latest/)
