# Android and iOS Application Security

## Mobile threat model

Mobile apps run on user-controlled devices and communicate over networks. Threats include insecure local storage, weak authentication/session handling, excessive permissions, insecure inter-process communication, deep-link abuse, certificate validation failures, exposed API keys, debug builds, insecure WebViews, reverse engineering and supply-chain compromise.

## Android architecture

Understand APK/AAB packaging, manifest, activities, services, broadcast receivers, content providers, intents, permissions, app sandbox, UID isolation, Keystore, ART/Dalvik, JNI and signing. App components exported to other apps need explicit permission/validation. Deep links and intent filters can create entry points.

Security considerations:
- Use Android Keystore for key material.
- Avoid storing secrets in plaintext preferences/databases.
- Protect exported components and validate intent data.
- Use HTTPS with certificate validation.
- Restrict WebView JavaScript/interface exposure.
- Request minimal permissions.
- Protect backups and debug configuration.
- Use Play Integrity/platform attestation as one signal, not the sole trust decision.

## iOS architecture

Understand app sandbox, entitlements, provisioning profiles, code signing, Keychain, Data Protection classes, App Transport Security, URL schemes, universal links, extensions and privacy permissions. Avoid sensitive data in logs, pasteboard, caches or insecure backups. Use Keychain and platform cryptographic APIs.

## Mobile testing

OWASP MASVS defines security requirements; MASTG provides testing guidance. Examine storage, cryptography, authentication, network communication, platform interaction, code quality/resilience and privacy. Use emulators/simulators, test devices and apps you own or are authorised to assess.

## Static and dynamic analysis

Static analysis inspects manifests, resources, bytecode, native libraries, strings, permissions and configuration. Dynamic analysis observes runtime requests, storage, IPC, certificate validation and behaviour. Rooted/jailbroken devices change threat conditions; document test environment. Decompilation may be incomplete or misleading.

## API boundary

A mobile app is an untrusted client. Do not put backend secrets in the app. Enforce all authorization on the server, use short-lived tokens, protect refresh flows, bind operations to the authenticated user and rate-limit sensitive actions. Obfuscation makes analysis harder but is not a security boundary.
