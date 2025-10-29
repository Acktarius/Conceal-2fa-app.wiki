# Authenticator Page

The Authenticator page is where you view and manage all your 2FA codes.

<img src="https://github.com/Acktarius/Conceal-2fa-app/raw/main/fastlane/metadata/android/en-US/images/phoneScreenshots/main-menu.png" alt="Main Menu" width="50%">

## Viewing 2FA Codes

- **All Services**: Your 2FA services are displayed as cards
- **Current Code**: Each service shows a 6-digit code that updates every 30 seconds
- **Service Info**: Tap any service to see details and options

## Adding Services

### Scan QR Code (Recommended)
1. Tap the **"+"** button or **"Add Service"**
2. Select **"Scan QR Code"**
3. Point your camera at the QR code from the service provider
4. The service is automatically added with correct settings

### Manual Entry
1. Tap **"+"** button
2. Select **"Enter Manually"**
3. Enter the service name (e.g., "Gmail", "GitHub")
4. Enter the secret key (usually a long string of letters and numbers)
5. Tap **"Add"**

## Managing Services

### Delete Service
- Click on the trash icon on a service card,
- Corfirm to delete the service → **"Delete"**
- **Note**: Deleted services go to Trash (see Settings → Storage)

### Edit Service
- *not available yet*

## Broadcast 2FA Code

Share a 2FA code with someone quickly:
1. Tap a service card
2. Select **"Broadcast Code"**
3. Recipient address is set in your setting page (default is your own for quick copy/paste)
4. The code is sent via encrypted autodestruct message
5. Perfect for sharing with significant other or accessing from another device

**Use Case**: Want to quickly copy/paste your 2FA code to another device? Broadcast it to yourself! [1]


## Save to Blockchain

If automatic blockchain sync is **not** enabled:
1. Tap a service card
2. Select **"Save to Blockchain"**
3. Manual backup to blockchain (requires sufficient CCX balance)

If automatic sync **is** enabled:
- Codes are automatically backed up when added
- No manual action needed

---

**Next**: Learn about the [Wallet](Wallet.md) page for managing your CCX balance and transactions.

[1]: Other device needs a Conceal wallet installed.
