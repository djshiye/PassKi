# PassKi design

Status: approved direction (bridge to iCloud Keychain). Phase 0 not started.

## Goal

Sign in with a passkey in Chrome or Firefox on Linux and approve it on an iPhone with **one notification tap and Face ID**. No QR code.

iOS never lets an app use a passkey from the background: the Face ID sheet needs the app on screen. "Tap + Face ID" is the best experience iOS allows.

## Why the built-in way can't do this

Chrome on Linux supports the FIDO cross-device protocol ("hybrid"), and Firefox can through a community add-on. Both work with an iPhone, but **iOS requires a QR scan every time**. The protocol's "remember this phone" mode (state-assisted linking) is implemented only by Google's Android services, not by iOS.

## Key platform facts

- iOS 17.4+ apps that hold Apple's managed `com.apple.developer.web-browser` entitlement can ask iOS to sign with the user's iCloud Keychain passkeys for **any** website, passing in that website's origin and challenge (`ASAuthorizationWebBrowserPublicKeyCredentialManager`, `ASAuthorizationWebBrowserPlatformPublicKeyCredentialAssertionRequest.clientData`).
- To get that entitlement the app must be a genuine browser: it handles http/https links, shows a URL field on launch, and renders pages as-is. Apple can decline.
- iOS builds its own `clientDataJSON`. A Linux virtual security key (CTAP over uhid) only receives the browser's *hash* of client data, which iOS can't reproduce. So this design needs a **browser extension**, which passes the origin and challenge themselves.

## Options considered

Hard requirement: no QR scan per login. Weights: experience 35%, security 30%, uses existing passkeys 15%, feasibility 10%, effort 10%.

| Option | UX | Security | Existing passkeys | Feasible | Effort | Score |
|---|---|---|---|---|---|---|
| **B. Bridge to iCloud Keychain** (chosen) | 9 | 8 | 10 | 5 | 5 | **8.1** |
| C. PassKi's own Secure Enclave vault + Linux virtual security key | 9 | 9 | 4 | 8 | 4 | 7.7 |
| D. Third-party password manager extension | 6 | 7 | 3 | 10 | 10 | 6.7 |
| A. Stock hybrid | fails the requirement | | | | | out |

Option C is the fallback if Apple declines the entitlement. Pairing, transport, host and relay carry over unchanged.

## Components

| Component | Language | Role |
|---|---|---|
| `extension/` | TypeScript, Manifest V3 (Chrome + Firefox) | Catches `navigator.credentials.get/create` for passkeys only and forwards them. Falls back to the browser's own flow on cancel or timeout. |
| `crates/passkid` | Rust | Native-messaging host. Holds pairing keys in the desktop keyring (Secret Service, TPM-sealed where available). Runs the encrypted session and requests the wake-up push. |
| `crates/passki-proto` | Rust | Shared message types, encoding and crypto. |
| `crates/passki-relay` | Rust (axum) | Stateless forwarder of encrypted bytes, keyed by a random channel id. Sends the APNs wake-up. Stores nothing. |
| `ios/` | Swift, SwiftUI | Pairing, approval screen, the minimal browser that the entitlement requires, and the passkey request to iOS. |

## Sign-in flow

```
Page ──get()──▶ Extension ──native msg──▶ passkid ──Noise IK (E2E)──▶ Relay ──▶ PassKi iOS
                  │                                     │ APNs wake (opaque id)     │
                  │ origin from browser, rpId checked   └──────────────────────────▶ notification
                  ◀───────────── assertion ◀──────────────────────────────── Face ID + iCloud Keychain
```

1. The extension takes the origin from the browser (`sender.origin`), never from the page, and checks that `rpId` is a registrable suffix of it (Public Suffix List).
2. `passkid` encrypts the request and asks the relay to wake the phone. The browser shows "Sent to your iPhone" with a "Use another method" button.
3. The iPhone shows a time-sensitive notification naming the site and the computer. Tapping it opens PassKi, which shows the same details and calls iOS. Face ID approves.
4. The assertion (`clientDataJSON`, `authenticatorData`, signature, `userHandle`, credential id) returns over the same session. The extension resolves the page's promise.

Registration follows the same path and saves the new passkey to iCloud Keychain.

## Pairing

Once per computer: `passkid` shows a QR code, the phone scans it, both sides exchange long-term X25519 keys and pin each other. Every session uses the Noise `IK` pattern (`snow` on Linux, CryptoKit on iOS). Either side can unpair; unpairing from the phone revokes a lost computer.

## Threat model

| Threat | Defence |
|---|---|
| Phishing site asks for another site's passkey | Origin from the browser and `rpId` checked against the Public Suffix List. The phone shows the real site. |
| Relay compromised | End-to-end encryption with pinned keys. Relay sees only timing and size. |
| Push spam, approval fatigue | Only a paired computer can create requests. Rate limits at host and relay. 60-second expiry. Face ID on every approval. |
| Replay | Fresh website challenge, Noise nonces, unique request ids. |
| Stolen computer | Still needs the owner's face on the owner's phone. Unpair from the phone. |
| Malicious extension update | No remote code, pinned dependencies, minimal permissions, signed reproducible releases. |
| Secrets in this public repo | See [SECURITY.md](../SECURITY.md). |

## Plan

| Phase | Scope | Exit test |
|---|---|---|
| 0. Spike | Apply for the browser entitlement. Prove on a real iPhone that iOS signs for a website with an origin and challenge from another machine. Check whether PassKi must be the default browser. | A real sign-in completes from a test page |
| 1. Sign-in MVP | Chrome extension, `passkid`, relay, iOS app, pairing | Sign in to 3 real sites with tap + Face ID |
| 2. Complete | Registration, Firefox, fallback button, unpairing, polished UI | Full browser/site test matrix passes |
| 3. Hardening | Threat-model review, fuzzing parsers, signed releases, install guide | Security review clean |

## Costs

- Apple Developer Program, US$99 per year: needed for push notifications and for keeping the app on a phone.
- Relay: a free hosting tier is enough for one person.

### Sideloading

Installing PassKi with a sideloading app signed by a free Apple ID:

| Need | With sideloading only | Why |
|---|---|---|
| Browser entitlement to use iCloud Keychain passkeys (option B) | Not possible | Apple grants this managed entitlement per app after a request that requires a paid membership. iOS enforces it; re-signing can't add it. |
| Push notifications | Not possible directly, avoidable | Free teams can't use APNs. The free ntfy app can show the notification instead; its tap opens PassKi through a link carrying only a random request id. |
| Secure Enclave keys and Face ID (option C) | Works | Standard app features. |
| Keeping the app installed | Works with care | Re-signed every 7 days. Re-signing under a different team cuts the app off from its keychain items, so every site needs a backup sign-in method. |

Sideloading makes option C free; option B still requires the paid program.

## References

- [Preparing your app to be the default browser](https://developer.apple.com/documentation/xcode/preparing-your-app-to-be-the-default-browser)
- [ASAuthorizationWebBrowserPublicKeyCredentialManager](https://developer.apple.com/documentation/authenticationservices/asauthorizationwebbrowserpublickeycredentialmanager)
- [Browser assertion request with client data](https://developer.apple.com/documentation/authenticationservices/asauthorizationwebbrowserplatformpublickeycredentialassertionrequest)
- [Apple forums: browser passkey entitlement on iOS](https://developer.apple.com/forums/thread/837755)
- [Apple forums: iOS lacks hybrid state-assisted linking](https://developer.apple.com/forums/thread/747280)
- [Google: passkey support environments](https://developers.google.com/identity/passkeys/supported-environments)
