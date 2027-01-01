# YubiKey Guides

A collection of practical guides for configuring and using YubiKeys and Yubico Security Keys in personal and corporate environments.

These guides draw on hands-on experience with day-to-day security tasks, from provisioning a key for a colleague to protecting a personal password database. They complement Yubico’s official documentation with configuration examples, checks, and recovery procedures.

## Guides

### SSH and Git Signing

| Guide | Platform |
| --- | --- |
| [Security Key by Yubico — SSH and Git signing with FIDO2](yubico-security-key-ssh-macos.md) | macOS |
| [YubiKey 5 — SSH with PIV and optional OpenPGP signing](yubikey-piv-ssh-and-openpgp-macos.md) | macOS |
| [YubiKey 5 — SSH with PIV and GnuPG integration](yubikey-piv-ssh-and-gpg-setup-debian.md) | Debian |

### OpenPGP

| Guide | Platform |
| --- | --- |
| [Create an OpenPGP key, back it up, and transfer it to a YubiKey](yubikey-openpgp-setup-macos.md) | macOS |

### Password Management

| Guide | Platform |
| --- | --- |
| [Use a YubiKey as a second factor for KeePassXC](yubikey-keepassxc.md) | Debian (tested), macOS (expected to work, untested) |

### Key Migration

| Existing key | Platform | Guide |
| --- | --- | --- |
| OpenPGP | macOS | [EN](migration/yubikey-openpgp-key-migration-howto-macOS-EN.md) |
| OpenPGP | Debian | [EN](migration/yubikey-openpgp-key-migration-howto-debian-EN.md) · [RU](migration/yubikey-openpgp-key-migration-howto-debian-RU.md) |
| RSA SSH via PIV | Debian | [EN](migration/yubikey-piv-ssh-key-migration-howto-debian-EN.md) · [RU](migration/yubikey-piv-ssh-key-migration-howto-debian-RU.md) |

### Provisioning and Administration

| Resource | Platform |
| --- | --- |
| [YubiKey 5 PIV provisioning quick reference](yubikey-piv-ssh-macos-quick-reference.md) | macOS |
| [Interactive PIV provisioning script for a new YubiKey 5](provision-yubikey-piv.sh) | macOS |

## Choosing the Right Hardware

**Security Key by Yubico** supports FIDO2 for SSH access and Git signing with OpenSSH’s `ed25519-sk` key type.

**YubiKey 5** also supports PIV, OpenPGP, and OTP. Choose it if you want to import an existing RSA SSH key, use OpenPGP for signing and decryption, or unlock KeePassXC with a password and a touch of the key. The KeePassXC guide uses challenge-response over USB through the OTP application.

For PIV with Ed25519 on macOS, check that your versions of OpenSSH and the PKCS#11 provider work together with your device. Run the guide’s end-to-end signing tests before relying on the setup.

## Security Considerations

- **Back up your keys before resetting a YubiKey or importing a private key.** If you import an existing key, protect the original and every backup copy.
- Protect the local handle for a resident FIDO2 SSH credential with a passphrase.

## Contributing

Contributions, corrections, and additional practical guides based on real-world experience are welcome.

## License

MIT — see [LICENSE](LICENSE).
