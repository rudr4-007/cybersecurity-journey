# Identity, Authentication, Authorization, MFA and Session Security

## Identity lifecycle

Identity management covers proofing, enrolment, authentication, authorization, provisioning, review, recovery, suspension and deprovisioning. An identity may be human, workload, service, device or application. Shared accounts weaken accountability. Joiner/mover/leaver processes must revoke access promptly and preserve required audit data.

## Authentication factors

- Something you know: password/PIN.
- Something you have: hardware security key, authenticator device, smart card.
- Something you are: biometric trait.

Two different passwords are not two factors. MFA combines independent factor categories. Phishing-resistant methods such as FIDO2/WebAuthn security keys or passkeys reduce credential replay/phishing risk compared with OTP-only designs.

## Passwords

Use long unique passwords, password managers, block known-compromised values and rate-limit attempts. Avoid forced frequent changes without evidence of compromise; require reset on suspected exposure. Store passwords using salted adaptive KDFs such as Argon2id, scrypt or bcrypt. Never store plaintext or reversible encryption for normal login passwords.

## Authentication versus authorization

Authentication verifies an identity; authorization decides what actions/data it may access. Authorize on the server for every request. Apply object-level, function-level and property-level access checks. Do not trust user IDs, roles, tenant IDs or flags supplied by the client without validating against the authenticated principal.

## Access control models

- DAC: owner controls access.
- MAC: system-enforced labels/policy.
- RBAC: permissions attached to roles.
- ABAC: policy uses attributes such as subject, resource, action and environment.
- ReBAC: relationships determine access.
- ACL: object-level list of principals and rights.

Use deny-by-default and least privilege. Review role explosion, inherited permissions, stale grants and privilege escalation through administrative workflows.

## Sessions

A session associates requests with authenticated state. Session identifiers are bearer secrets. Generate unpredictable IDs with a CSPRNG, rotate them after login/privilege changes, invalidate them on logout/password reset as appropriate, set idle and absolute expiry, protect cookies with Secure/HttpOnly/SameSite, avoid URL tokens and use TLS.

Session fixation occurs when an attacker can cause a victim to use a known session ID. Session theft can occur through XSS, malware, insecure transport or storage. Reauthentication may be required for sensitive actions.

## JWT

JSON Web Token often has header, payload and signature/MAC in compact representation. A signed JWT is integrity-protected, not encrypted by default. Validate algorithm policy, signature, issuer, audience, expiry, not-before, key ID handling and token purpose. Do not accept `none` or attacker-selected algorithms; do not mix token types/keys across contexts. Keep claims minimal and avoid sensitive data in payloads.

## OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorisation framework for delegated access. OpenID Connect adds authentication/identity on top. Learn roles: resource owner, client, authorization server and resource server; scopes, consent, redirect URIs, state, nonce, PKCE, access tokens, refresh tokens and audience. Use Authorization Code flow with PKCE for public clients. Validate exact redirect URIs and issuer. Avoid implicit/password grants in modern designs. Protect refresh tokens and rotate/revoke where supported.

## Identity federation and SSO

SAML, OIDC and OAuth support federation in different roles. Validate signatures, issuer, audience, recipient, time conditions and replay protections. Misconfigured trust or signing keys can allow assertion/token forgery. Plan key rollover and metadata trust.

## Password reset and account recovery

Recovery is an authentication path and must be as strong as normal login. Use one-time high-entropy tokens, short expiry, single use, rate limits, generic responses where needed and notification. Avoid security questions as sole proof. Invalidate sessions/tokens after sensitive recovery events.
