> English notes based on the Japanese article [なぜパスキーは安全だと言われている？自分の言葉で説明できますか？](https://qiita.com/TooMe/items/d7a8c1821456a5db8464) by @TooMe (Qiita, 2026-12-02). These are my own notes, not a translation. Read the original for the full text.

## The question
Google, Apple and Microsoft keep asking us to create a passkey. Can I explain in my own words *why* a passkey is safer than a password?

## Authentication vs. authorization
- **Authentication (AuthN)**: who are you? **Authorization (AuthZ)**: what are you allowed to do? AuthN comes first.
- Hotel analogy: check-in = authentication, room key = authorization. The key doesn't check who holds it, expires, opens only some doors and can be revoked. A thief holding it gets in.
- OAuth hands out scoped, time-limited tokens instead of the password.
- Authorization is only as strong as the authentication in front of it.
- `401 Unauthorized` = missing/invalid credentials (re-auth may help). `403 Forbidden` = authenticated but not allowed (re-auth won't help).
- Logged in ≠ permitted. Forgetting the authorization check (e.g. changing an ID in the URL shows someone else's data) is a common bug.

## How attacks evolved
1. **Credential stuffing**: leaked passwords reused on other sites.
2. **Phishing**: a fake site collects what you type.
3. **AiTM (adversary-in-the-middle) phishing**: the fake site relays your input, OTP included, to the real site in real time.
4. **Malware**: takes over the device and acts after login.

A stronger password alone doesn't solve this anymore.

## What's wrong with passwords
- The user and the service **share the same secret**, so:
  - the service can leak it (misconfig, insiders, plaintext logs);
  - leaked hashes of weak passwords can be cracked;
  - reuse spreads one breach to many accounts;
  - a fake site can accept it, because people can't reliably spot fakes.
- **More passwords ≠ MFA.** Factor types: *knowledge* (password, PIN, secret question), *possession* (phone, security key), *inherence* (fingerprint, face). MFA needs two *different* types. Password + secret question is multi-step, not multi-factor.
- Password + OTP (SMS or authenticator app) is real 2FA, but AiTM still relays the OTP. **While a human types a secret, phishing can capture it.** Passkeys remove the typed secret.

## How passkeys work
- Built on **FIDO2 / WebAuthn** (FIDO Alliance + W3C), using public-key cryptography with **one key pair per service**.
- **Private key** stays on the device or in the password manager and is never sent to the service. Cloud sync between devices is end-to-end encrypted.
- **Public key** goes to the service. It's fine if it leaks.
- **Registration**: the device creates a key pair for that service's domain, keeps the private key, and sends the public key.
- **Login**: challenge-response. The server sends a fresh challenge, the device signs it, and the server checks the signature with the public key.
- Fingerprint/face/PIN only unlock the private key **locally**. Biometrics never reach the server.

## Why passkeys are called secure
1. **A server breach gives attackers nothing useful.** Public keys can verify a signature but can't create one.
2. **Phishing sites get no signature.** The passkey is bound to its domain (the RP ID), and the browser/OS enforces that, so a lookalike domain never gets a signature. With no signature to relay, AiTM fails. This is the biggest win.
   - Caveat: if password login is still enabled, the fake site just says "passkey unavailable, use your password". Example: SBI Securities (Japan) lets users turn on passkey-only web login from 2026-01-17. Their advice: if a site doesn't offer passkey login, or it fails after you set one up, suspect phishing.
3. **No reuse.** Separate keys per service, so one breach stays contained.

## What passkeys don't protect against
- **A compromised device.** Example: a fake "TikTok18+" Android app installed from outside the store (via ads/SMS links) used accessibility permissions to control phones remotely and make payments/transfers. Passkeys protect the moment of login, not what happens afterwards on an infected device.
- **Session theft.** After login, cookies/tokens are the "room key". Steal them and the passkey is bypassed.
- **Weak account recovery.** If recovery falls back to password or SMS, attackers go through that open window.
- **Synced passkeys depend on the sync account** (iCloud Keychain, Google Password Manager): its login, its recovery, and the device lock or PIN. For example, restoring Google Password Manager passkeys on a new device needs the Google login plus an existing Android screen lock or the GPM PIN.

## Checklist for developers adding passkeys
- Plan the transition. As long as password login exists, password attacks still work, so consider letting users turn passwords off.
- Don't let account recovery become the weak point.
- Make lost/replaced-device flows smooth, or users will leave.
- Secure sessions separately. Passkeys only cover the login itself.

## Can I explain it now?
- The difference between authentication and authorization
- Why stacking passwords isn't MFA
- Why passkeys stop attacks that OTPs can't (domain binding + no shared secret)
- What passkeys still don't cover (infected device, session theft, recovery, sync account)

## References (cited by the original article)
- [Microsoft: AiTM phishing → cookie theft → BEC (2022)](https://www.microsoft.com/en-us/security/blog/2022/07/12/from-cookie-theft-to-bec-attackers-use-aitm-phishing-sites-as-entry-point-to-further-financial-fraud/)
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [FIDO Alliance: Passkeys](https://fidoalliance.org/passkeys/)
- [W3C WebAuthn Level 3: Relying Party Identifier](https://www.w3.org/TR/webauthn-3/#relying-party-identifier)
- [Google: Security of Passkeys in the Google Password Manager (2022)](https://security.googleblog.com/2022/10/SecurityofPasskeysintheGooglePasswordManager.html)
- [Chrome: syncing passkeys in Google Password Manager (2024)](https://developer.chrome.com/blog/passkeys-gpm-desktop)
- [piyolog: fake TikTok app remote control & fraud (JP)](https://piyolog.hatenadiary.jp/entry/2026/11/11/094815)
