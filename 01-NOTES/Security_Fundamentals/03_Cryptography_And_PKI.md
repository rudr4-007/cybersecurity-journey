# Cryptography, Hashing, Key Exchange, Signatures, PKI and TLS

## Security goals

Cryptography can provide confidentiality, integrity, authentication, key establishment and non-repudiation-like evidence under a trust model. It cannot fix poor key management, insecure endpoints, weak authorization or application logic. Do not invent cryptographic algorithms or protocols.

## Symmetric cryptography

Symmetric encryption uses a shared secret key. Modern authenticated encryption (AEAD), such as AES-GCM or ChaCha20-Poly1305, provides confidentiality and integrity. Nonce/IV requirements are algorithm-specific. Reusing a nonce with the same AES-GCM key is catastrophic. Use vetted libraries, unique nonces and clear key lifecycle controls.

Block cipher modes such as ECB, CBC, CTR and GCM have different properties. ECB reveals repeated patterns; CBC/CTR without authentication can be malleable. Use AEAD rather than designing custom encrypt-then-MAC unless a protocol standard explicitly requires a reviewed construction.

## Hashing and MACs

A cryptographic hash is one-way and fixed length. SHA-256 and SHA-3 are common general-purpose secure hashes. MD5 and SHA-1 are broken for collision resistance and should not be used for security decisions. HMAC authenticates a message with a secret key. Passwords require a deliberately slow password KDF, not a fast hash.

## Public-key cryptography

Asymmetric algorithms use a public/private key pair. RSA, elliptic-curve cryptography and modern signature/key-exchange schemes have different security assumptions. Public-key cryptography can establish shared secrets or create signatures. Use current standards and key sizes from trusted guidance; avoid hand-rolled parameter choices.

## Digital signatures

A signature is created with a private key and verified with a public key. It detects modification and authenticates possession of the corresponding private key. The verifier still needs to trust the key-to-identity binding. Protect private keys, restrict signing authority, log use and rotate/revoke when compromised.

## Key exchange

Diffie-Hellman and elliptic-curve Diffie-Hellman allow parties to establish a shared secret over an observed channel. Authentication is necessary to prevent a man-in-the-middle attack. Ephemeral key exchange can provide forward secrecy when session keys are not derivable from long-term keys.

## PKI and X.509

A Public Key Infrastructure binds public keys to identities through certificates signed by Certificate Authorities. A certificate includes subject/SAN, public key, validity, issuer, key usage and extensions. Validation includes chain building, trust anchor, hostname/SAN, expiry, revocation/policy as implemented and algorithm constraints.

Root CAs are trust anchors; intermediates issue end-entity certificates. Certificate Transparency monitors publicly trusted issuance. OCSP/CRLs provide revocation information, but deployment and client behaviour vary. Private PKI needs secure issuance, renewal, revocation, key custody and audit.

## TLS

TLS authenticates a server (and optionally a client), negotiates keys and protects application data. TLS 1.3 removes several legacy features and uses modern handshake/key schedule design. Disable obsolete SSL/TLS versions and weak cipher suites according to current platform guidance. Validate certificates and hostnames. Use HSTS for suitable websites; do not treat it as a substitute for correct TLS configuration.

## Cryptographic failures

Common failures include weak/randomness reuse, nonce reuse, key leakage, invalid certificate checking, hard-coded keys, poor password hashing, unauthenticated encryption, downgrade, padding-oracle-style error leakage, algorithm confusion, unsafe custom protocols and incorrect key rotation.

## Cryptographic agility and key management

Inventory algorithms and keys, track expiration/ownership, automate rotation, separate keys by purpose/environment, protect KMS/HSM access, log key operations and define revocation/recovery. Plan crypto agility for new standards and deprecation. Post-quantum migration requires inventory and standards-aware implementation; do not replace algorithms ad hoc.

## Learning references

[NIST Cryptographic Standards](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines), [CryptoHack](https://cryptohack.org/), [Cryptopals](https://cryptopals.com/) and [Crypto 101](https://crypto101.io/).
