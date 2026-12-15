# vaultsurf.github.io
# VaultSurf

A lightweight password manager that runs entirely in your browser. Your vault is encrypted on your device and never sent to a server.

**Live app:** https://vaultsurf.github.io

> **Status:** Personal learning project. It has not had an independent security audit, so don't use it as the only place you keep critical passwords.

## Features

- **Vault creation and unlock:** create a vault protected by a master password, and unlock it later.
- **AES-256-GCM encryption:** the vault is encrypted before it is saved.
- **PBKDF2 key derivation:** SHA-256 with 600,000 iterations turns your master password into an AES-256 key.
- **Per-vault salt and random IV:** a random 16-byte salt for each vault, and a fresh 12-byte IV every time the vault is saved.
- **Credential management:** add, edit, delete, search, reveal and copy entries.
- **Password generator:** uses the browser's cryptographically secure random number generator.
- **Strength and reuse hints:** shows an estimated strength and flags weak or reused passwords.
- **Encrypted backup export/import:** move or restore your vault without ever exposing plaintext.
- **Master-password change:** re-encrypts the vault with a new key and a fresh salt.
- **Breach check:** checks a password against Have I Been Pwned using k-anonymity (only the first 5 characters of its SHA-1 hash are sent).
- **Failed-unlock throttling:** adds a growing delay after wrong master-password attempts.
- **Auto-lock:** locks after 5 minutes of inactivity, or after the tab has been hidden for 1 minute.
- **Clipboard clearing:** tries to clear a copied value after 15 seconds.

## Getting started

1. Open **https://vaultsurf.github.io**
2. Create a strong, unique master password (at least 12 characters).
3. Add your entries.
4. **Export an encrypted backup** and keep it somewhere safe.

> ⚠️ **There is no password recovery.** If you forget your master password, your vault can't be decrypted, not even by the developer.

## Where your data lives

Your encrypted vault is stored in your browser's **local storage** for this exact address. That means:

- It does **not** sync between devices or browsers. Chrome, Edge and your phone each have their own separate vault.
- It does **not** appear in your browser's built-in password manager.
- Clearing site data or browsing data for this site **deletes the vault**. Keep a backup.
- A different address (for example `localhost`) is a separate, empty vault.

**To move your vault:** use **Export backup** in the old browser or address, then **Import** on the new one.

## How encryption works

1. When you create a vault, the app generates a random 16-byte salt.
2. PBKDF2 (SHA-256, 600,000 iterations) derives a 256-bit AES key from your master password and the salt.
3. Your entries are converted to JSON.
4. AES-GCM encrypts the JSON with a fresh random 12-byte IV, and authenticates the format and key-derivation settings along with it.
5. The app saves an encrypted package (version, KDF settings, salt, IV, ciphertext) to local storage.
6. When you unlock, the key is derived again. A wrong password, or a modified vault, makes decryption fail.
7. Exported backups contain this same encrypted package, never plaintext.

## Run it locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000. Browser cryptography requires `localhost` or HTTPS.

## Limitations

- **Not independently audited.**
- **A compromised device or browser can expose your passwords:** malware, malicious extensions, or someone using your unlocked session.
- **Local storage isn't tamper-proof:** anyone with access to your browser profile can copy, delete or replace the encrypted vault.
- **Throttling only works in the browser:** someone who copies your vault can try passwords offline. A strong master password is your real protection.
- **Backups:** they are encrypted, but anyone who gets a backup can try to guess your master password. Store backups securely and test restoring them.
- **Breach check:** it makes an outside request to the Pwned Passwords API and only works when that service is up.
- **Strength estimates are guesses:** they are not a guarantee.

## Security

This site is served from this repository through GitHub Pages. Anyone who can push to this repository can change the code that handles your master password, so the account that owns it uses two-factor authentication.

To report a vulnerability, please open a private security advisory under this repository's **Security** tab rather than a public issue.
