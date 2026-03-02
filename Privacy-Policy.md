# Privacy Policy for Conceal Authenticator

_Last updated: March 2, 2026_

This Privacy Policy describes how **Conceal Authenticator** handles your information. Conceal Authenticator is developed by **Acktarius** for **Nodes and Bits Inc.**

If you have any questions about this policy, you can contact us at:  
[nodesandbits@protonmail.com](mailto:nodesandbits@protonmail.com)

---

## Data Collection

- Conceal Authenticator does **not** collect, store, or process any personal data on its own servers.  
- All wallet data, keys, accounts, and settings remain on your device and are **not** transmitted to us.

---

## Use of Third-Party Services

- Conceal Authenticator uses the **Conceal Network blockchain** to create a transaction that contains an encrypted backup message.  
- Nodes on the Conceal Network may be selected randomly, or the user may choose a node, including one that they operate themselves.  
- The anonymity of transactions is provided by the Conceal Network’s underlying blockchain mechanisms.

---

## Storage of Sensitive Information

- Sensitive information (including wallet data, private keys, shared keys, and app settings) is stored **locally** on your device.  
- This data is stored using the device’s secure storage mechanisms and is protected by biometric authentication or an application password, depending on your configuration.  
- The message containing the shared key is encrypted using the **ChaCha12** cipher before being included in a blockchain transaction.

---

## Security and Encryption

- The App uses industry‑standard cryptographic libraries and algorithms, including **libsodium**, the **CryptoNote** protocol, and a **ChaCha12** implementation based on published specifications, to protect user data.
- The App also uses standard HMAC‑based hash functions (HMAC‑SHA1, HMAC‑SHA256, and HMAC‑SHA512) to derive time‑based one‑time passwords (2FA codes) from Base32‑encoded shared secrets, in line with common TOTP practices.
- Encryption and hashing are used solely to secure wallet data, private keys, shared keys, 2FA codes, backup messages, and related settings, both on the device and when interacting with the Conceal Network blockchain.
- The App does not implement or use any proprietary, secret, or unpublished encryption algorithms.
- The App does not provide general‑purpose encryption services or tools for third parties; cryptographic functions are only used internally to protect user data and generate authentication codes.
- Sensitive information (wallets, keys, shared secrets, and configuration data) is stored locally on your device using secure storage mechanisms and is protected by biometric authentication and/or an application password, depending on your settings.
- Backup messages sent through the Conceal Network blockchain are encrypted before transmission so that only the intended user can access the underlying data.
- While we implement strong security measures, you are responsible for maintaining the security of your device (including OS updates, strong passwords, and biometric protection) and for safeguarding your recovery information (such as seed phrases and backups).


---

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be posted on this page with an updated “Last updated” date. Your continued use of the App after changes are posted will be deemed acceptance of the updated policy.

---

## Reporting Issues

If you find a bug, security issue, or have concerns about privacy, please open an issue on our GitHub repository:

[https://github.com/Acktarius/Conceal-2fa-app/issues](https://github.com/Acktarius/Conceal-2fa-app/issues)
