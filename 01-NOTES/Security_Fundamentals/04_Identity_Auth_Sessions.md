# Identity, Authentication, Authorisation and Sessions

## 1. Identity and access control

- Identification: claiming an identity (e.g. username).
- Authentication: proving the claim (password, key, biometric, MFA).
- Authorisation: deciding what the authenticated principal may do.
- Accounting/auditing: recording actions for accountability.

Authentication does not imply authorisation. Every object/action needs an appropriate access-control check.

## 2. Authentication factors

- Something you know: password/PIN.
- Something you have: hardware token/security key/device.
- Something you are: biometric characteristic.

MFA uses independent factors. Password plus a second password is not meaningful MFA. Phishing-resistant FIDO2/WebAuthn security keys/passkeys are strong options.

## 3. Password security

Use unique long passwords and password managers. Systems should store salted, slow password hashes using a dedicated password-hashing algorithm. Rate-limit authentication, monitor credential stuffing, protect reset flows and avoid revealing whether an account exists when that creates risk.

## 4. Authorisation models

- RBAC: role-based access control.
- ABAC: attribute-based access control.
- DAC: discretionary access control.
- MAC: mandatory access control.
- ACL: access-control list.

Apply least privilege and deny by default. Check authorisation on the server for every request, not just in the UI.

## 5. Sessions and tokens

A session associates requests with authenticated state. A session cookie should be unpredictable, protected with `Secure`, `HttpOnly` and appropriate `SameSite`, and rotated after login/privilege change. Expire sessions and support revocation/logout. Protect tokens from logs, URLs and source control.

JWT is a token format, not an encryption system. Validate signature, allowed algorithm, issuer, audience, expiry and intended use. Do not trust unverified claims or put secrets in a merely encoded JWT.

## 6. OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorisation framework for delegated access. OpenID Connect adds an identity layer. Learn authorisation code flow with PKCE, scopes, redirect URI validation, state/nonce, token lifetimes and refresh token protection. Avoid obsolete implicit-flow examples as a default.

## Resources

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [OpenID Connect](https://openid.net/developers/how-connect-works/)
- [FIDO Alliance — Passkeys](https://fidoalliance.org/passkeys/)
