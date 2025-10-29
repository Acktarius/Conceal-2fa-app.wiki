# Settings Page

The Settings page lets you configure all aspects of the app.

<img src="https://github.com/Acktarius/Conceal-2fa-app/raw/main/fastlane/metadata/android/en-US/images/phoneScreenshots/settings.png" alt="Settings" width="50%">

## Theme

**Pick Your Favorite Color Theme**
- **Light Theme**: Clean and bright for daytime use
- **Orange Theme**: Warm and vibrant
- **Velvet Theme**: Elegant purple tones
- **Dark Theme**: Easy on the eyes, battery-friendly

Select your preferred theme - it persists across app restarts.

## 2FA Display

**You Can See the Future**
- Preview upcoming TOTP codes before they become active
- Useful for time-sensitive operations or when switching time zones
- Shows next 2-3 codes in sequence

## Wallet Management

### Rescan Wallet

Think you missed a key or transaction?

1. Tap **"Rescan Wallet"**
2. Choose scan option:
   - **From Creation Height**: Start from when wallet was created
   - **Custom Height**: Enter specific block height
3. Wallet rescans the blockchain from selected height

⚠️ **Warning**: Rescanning will slow down the app until sync completes. The app remains functional but may be slower during rescan.

### Backup Your 2FA Blockchain Wallet

**Recovery Seed Management**

- **Memorize** your 24-word Recovery Seed, or
- **Write it down** and store in a secure place

**Why Backup?**
- Very useful to import your wallet (with all your keys) on another device
- Required to recover all your 2FA codes if you lose your device
- Only way to access blockchain backups

**How to Backup:**
1. Go to Settings → **"Backup Wallet"**
2. Your 24-word seed phrase is displayed
3. Write it down on paper (multiple copies recommended)
4. Store in secure, separate locations

### Export Wallet

**QR Code Export**

Show the conversion of the recovery seed in a QR code:
1. Tap **"Export Wallet"**
2. QR code is displayed containing your seed phrase
3. Scan with another device to quickly import your wallet

**Use Case**: Quick transfer to another device via QR code scan.

## Blockchain

### Remote Node

**Node Selection**
- Nodes are selected randomly by default
- You can pick your favorite one, maybe even your own
- Better privacy and reliability options

**How to Configure:**
1. Tap **"Custom Node"**
2. Enter your preferred node URL
3. App will use your custom node for all blockchain operations

### Blockchain Sync

**Self-Explanatory**

If turned **ON**:
- Any new 2FA code shared key will be stored on blockchain
- Only if wallet is synced
- And wallet has sufficient amount to cover transaction (~0.0111 CCX)

If turned **OFF**:
- Codes stored locally only
- Manual backup option available per service

**Toggle**: Settings → **"Blockchain Sync"**

### Broadcast Code

**Recipient Configuration**

Set up an address if you wish to share your 2FA code to another device or significant other:
1. Tap **"Broadcast Code"** settings
2. Enter recipient wallet address
3. Default is set to yours (for quick copy/paste to another device)

**Use**: Share 2FA codes via encrypted autodestruct messages.

### Trust Anchor

**Payment ID Whitelist**

You should at least have one trusted payment ID:
- It's a way to confirm you know the sender of a 2FA shared key
- In case of backing up, the sender is yourself
- You can add more if you want to authorize another user to send you a shared key

**How It Works:**
1. Go to **"Trust Anchor"**
2. Generate or add payment IDs
3. Whitelist trusted payment IDs
4. Only messages from whitelisted IDs are accepted

## Security

### Biometric Authentication

**Face ID / Touch ID / Fingerprint**
- Unlock app and wallet using biometrics
- Faster and more convenient than password
- Falls back to password if biometric fails

### Password

If you choose password instead of biometrics:
- You'll need **at least 15 characters and symbols**
- Once password is set, **only password** can be used to unlock the app and wallet
- Cannot switch back to biometrics without resetting wallet (lose data)

⚠️ **Important**: Password cannot be recovered if forgotten. Your seed phrase is the only backup.

## Storage

### Trash / Clean

**Deleted Keys Management**

When a key is deleted from Home:
- It is sent to **Trash**
- With **Clean** option you can:
  - **Bring back to life**: Restore deleted keys
  - **Erase for good**: Permanently delete keys

**Access**: Settings → **"Storage"** → **"Trash"**

### Delete Wallet

**Wallet Deletion Options**

1. **Delete Wallet (Keep Local Mode)**
   - Deletes blockchain wallet
   - You can recover later if you backup your seed phrase
   - Will be in **local mode** (no blockchain features)
   - Keeps all app parameters

2. **Delete Entire Wallet and Parameters**
   - Deletes wallet AND all settings
   - Complete reset to factory state
   - ⚠️ Cannot recover without seed phrase backup

**Warning**: Only delete if you're sure and have backed up your seed phrase!

---

**Back to**: [Home](Home.md)

