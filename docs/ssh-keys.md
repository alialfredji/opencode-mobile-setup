# SSH Keys and iOS Apps

The script generates `~/.ssh/id_ed25519` (private key) and adds the public key to `~/.ssh/authorized_keys` on your Mac.

iOS terminal apps need the **private key** to authenticate — not the public key that the script prints at the end.

**To get your private key:**

```bash
cat ~/.ssh/id_ed25519
```

Copy the entire output including `-----BEGIN OPENSSH PRIVATE KEY-----` and `-----END OPENSSH PRIVATE KEY-----`. Paste it into your terminal app's key import (Settings → Keys → Import). Leave the passphrase blank — the script generated the key with no passphrase.

**Better long-term approach (key never leaves your phone):**

1. In Moshi/Blink: Settings → Keys → **Generate New Key** (ED25519)
2. Copy the public key the app shows you
3. On your Mac: `echo "<paste-public-key>" >> ~/.ssh/authorized_keys`
4. Delete the imported key from the app

This way the private key is generated on-device, lives in the iOS Keychain, and is protected by Face ID. It never travels anywhere.
