# Use a YubiKey as a second factor for KeePassXC

As security breaches affecting cloud infrastructure and online password managers become increasingly common, you may prefer to keep your credentials under your own control and store them locally. KeePassXC provides an open-source alternative to cloud-based password managers such as 1Password and LastPass, allowing you to manage your passwords in a locally stored, encrypted database without relying on third-party services.

This guide explains how to configure a YubiKey as an additional authentication factor for your KeePassXC database. The configuration uses the Yubico OTP application's HMAC-SHA1 Challenge-Response functionality over USB in OTP slot 1.

Once configured, knowledge of the master password alone is insufficient to unlock the database. To open the database, enter your master password and touch the YubiKey when prompted by KeePassXC. This physical interaction ensures that each cryptographic challenge-response operation requires your explicit authorization.

The guide also covers hardware-enforced configuration protection, secure backup of cryptographic secrets, and the provisioning of additional YubiKeys for redundancy and disaster recovery.

**Example system** — Debian, YubiKey 5 NFC, firmware 5.7.1, YubiKey Manager 5.6.1.

The examples were tested on Debian. The same procedure should work on macOS. For the Python check, use a Python environment that can import the `ykman` module.

## 1. Prepare the recovery data

1. Make a backup of the closed database (for example, `My-passwords.kdbx`).
2. Make sure that you can open the backup with the current credentials.
3. On a trusted computer, run each command in the table separately.

| Value | Command | Hex digits | Use |
| --- | --- | ---: | --- |
| HMAC secret | `openssl rand -hex 20` | 40 | Generate once. Use the same secret on each key for this database. |
| Slot access code | `openssl rand -hex 6` | 12 | Protect slot 1 against changes and deletion. |
| Configuration lock code | `openssl rand -hex 16` | 32 | Protect the USB and NFC application settings. |

The two codes can differ between keys. Record each code with the applicable key serial number.
Keep the secret and the codes in secure offline storage, separate from the database.
Anyone with the HMAC secret can make another key.

## 2. Check USB and NFC applications

Connect one key at a time. Run these commands on each key before you set the configuration lock code.

```bash
ykman config usb -l
ykman config nfc -l
```

Use this example for a workstation and a smartphone. Adjust the settings for your applications.

| Application | USB | NFC | Purpose |
| --- | --- | --- | --- |
| Yubico OTP | On | Off | KeePassXC challenge-response in slot 1 |
| FIDO U2F | On | On | Second-factor sign-in |
| FIDO2 | On | On | Passwordless or second-factor sign-in |
| PIV | On | On | Smart card operations |
| OpenPGP | On | On | Signing and decryption |
| OATH | Off | Off | No OATH credentials in this example |
| YubiHSM Auth | Off | Off | No YubiHSM 2 in this example |

Keep PIV and OpenPGP enabled on each connection where you use them.
For this procedure, KeePassXC requires only Yubico OTP over USB.
Enable OTP over NFC only if a mobile client needs NFC challenge-response.
Test that client with a copy of the database before you use it.

## 3. Configure the YubiKey

**CAUTION** — This procedure replaces the credential in slot 1. If you still use the factory Yubico OTP credential, stop.

Connect only one key at a time. Start with a key that has no slot access code or configuration lock code.

1. Run `ykman info` and `ykman otp info`. Check the serial number and slot status.
2. Make sure that **Yubico OTP** is enabled for USB. Check the other application settings before you lock them.
3. Run `ykman otp chalresp --touch 1`. Enter the HMAC secret at the prompt.
4. Run `ykman otp calculate 1 1122334455667788`. Touch the key when the LED flashes.
   Check that the response contains 40 hexadecimal digits.
5. Run `ykman otp settings 1 --new-access-code -`. Enter the slot access code twice. Confirm the change.
6. Run `ykman config set-lock-code`. Enter the configuration lock code. Confirm the change.

Check the configuration lock on each key.

```bash
python3 - <<'PY'
from ykman.device import list_all_devices

for device, info in list_all_devices():
    print(f"Serial: {info.serial}  Configuration locked: {info.is_locked}")
PY
```

Expect `Configuration locked: True` for each serial number. This check covers only the device configuration lock.

## 4. Add the YubiKey to KeePassXC

1. Connect the YubiKey. Open the original database.
2. Select **Database → Database Settings → Security → Database Credentials**.
3. Keep the existing password. Select **Add YubiKey Challenge-Response**.
4. Refresh the device list. Select **Slot 1** on the YubiKey.
5. Apply the changes. Save the database. Touch the key at each prompt.

## 5. Test the database

1. Close the database.
2. Open `My-passwords.kdbx` with the database password and the YubiKey.
3. Keep the original backup secure. Its previous access rules still apply.

KeePassXC requests a new response each time it saves the database. Automatic saves also require a touch.

## 6. Configure backup keys (optional)

You can configure a second, third, or additional YubiKey for the same database.
Each key works independently with the same database password.

1. Repeat sections 2 and 3 for each additional key. Use the original HMAC secret.
2. Compare the responses to the test challenge in section 3. If they differ, stop and check the new key.
3. Close the database. Connect only the new key.
4. Select slot 1 on the new key. Open the same database with the same password.
5. Store the backup key separately.

## References

- [KeePassXC FAQ](https://keepassxc.org/docs/#faq-yubikey-howto)
- [Video walkthrough](https://www.youtube.com/watch?v=vYUVzWDgmVc)
- [KeePassXC User Guide](https://keepassxc.org/docs/KeePassXC_UserGuide)
- [Yubico OTP commands](https://docs.yubico.com/software/yubikey/tools/ykman/OTP_Commands.html)
- [Yubico configuration commands](https://docs.yubico.com/software/yubikey/tools/ykman/Config_Commands.html)
- [Yubico OTP over USB and NFC](https://docs.yubico.com/software/yubikey/tools/authenticator/auth-guide/yubico-otp.html)
