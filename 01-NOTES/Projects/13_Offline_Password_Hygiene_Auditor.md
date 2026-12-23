# Project: Offline Password Hygiene Auditor (No Credential Collection)

## Purpose

Build a local checker that evaluates synthetic/example passwords or a user's manually entered password without transmitting it. It should teach password security rather than collect credentials.

## Features

- Evaluate length, common-pattern weakness, breached-password screening through a privacy-preserving method if implemented correctly, reuse warnings and passphrase structure.
- Generate passwords using Python `secrets` from a cryptographically secure alphabet or word list.
- Never log or store entered/generated passwords.
- Avoid sending passwords to external APIs in plaintext.
- Provide advice on password managers, MFA/passkeys and unique passwords.

## Strength estimation limitations

A simple character-class score is misleading. Human passwords are not uniformly random. Length, uniqueness, common patterns, breach prevalence and rate-limiting assumptions matter. Entropy calculations are meaningful only when the selection process is known and uniform.

## Test policy

Use synthetic inputs and test cases. Ensure application logs, crash reports and shell history do not capture entered secrets. Do not build features that attempt logins, crack third-party hashes or test exposed accounts.
