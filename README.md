# PassKi

Sign in with a passkey in your Linux browser and approve it on your iPhone with Face ID. No QR code, no camera.

> **Status:** design phase. Nothing to install yet.

## How it will work

1. A website asks your browser (Chrome or Firefox on Linux) for a passkey.
2. The PassKi extension hands the request to `passkid`, a small Rust service on your computer.
3. `passkid` sends it, end-to-end encrypted, to your paired iPhone and wakes it with a notification.
4. You tap the notification and look at your phone. iOS signs with the passkey already in your iCloud Keychain.
5. The answer comes back the same way and the website signs you in.

Read the full [design](docs/design.md).

## Security principles

- **Your passkeys never leave Apple's keychain.** PassKi only carries the signed answer.
- **The website's address comes from the browser, not the page,** so a look-alike site can't ask for another site's passkey.
- **End to end encrypted** between your computer and your phone. The relay only sees encrypted bytes.
- **Nothing secret in this repository.** Keys, certificates and provisioning profiles stay on your machines. Every push and pull request is scanned for secrets.

See [SECURITY.md](SECURITY.md) to report a vulnerability.

## License

[Apache 2.0](LICENSE)
