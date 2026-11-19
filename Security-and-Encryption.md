# Security, Encryption & TPM2 Architecture

SigmaOS provides defense-in-depth hardware and storage security, featuring Btrfs subvolumes, LUKS2 disk encryption, TPM2 automatic unlock, and UEFI Secure Boot enforcement.

---

## Security Pillars

1. **Defensive Storage Safety**: Non-destructive simulations by default; strict multi-flag confirmations for destructive installations.
2. **LUKS2 Full-Disk Encryption**: AES-XTS-PLAIN64 encryption on partition level, protecting all user data, configuration, and swap.
3. **TPM2 Hardware Binding**: Cryptographic key enrollment bound to PCR measurements via `systemd-cryptenroll`.
4. **UEFI Secure Boot**: Kernel and initramfs signature validation using `sbctl`.
5. **Bubblewrap Sandbox**: Unprivileged application isolation with passthrough controls.

---

## TPM2 Security Manager (`sigmaos-tpm`)

The `sigmaos-tpm` utility simplifies hardware security tasks:

```bash
# Check TPM chip capabilities and PCR banks
sigmaos-tpm status

# Check UEFI Secure Boot status
sigmaos-tpm secureboot

# Inspect all PCR measurements
sigmaos-tpm pcr-info
```

### Automatic LUKS2 Unlock via TPM2

Instead of typing your disk passphrase on every boot, you can bind the decryption key to your hardware's TPM chip, sealed against the firmware and Secure Boot state (PCR 0 + PCR 7):

```bash
# Enroll TPM2 key into LUKS keyslot
sudo sigmaos-tpm enroll-luks /dev/nvme0n1p2

# This runs:
# systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 /dev/nvme0n1p2

# In /etc/crypttab, enable auto-unlock:
# root UUID=<partition-uuid> none tpm2-device=auto,tpm2-pcrs=0+7

# Remove TPM2 slot if decommissioning hardware:
sudo sigmaos-tpm remove-luks /dev/nvme0n1p2
```

> [!IMPORTANT]
> If firmware, kernel, or Secure Boot signatures are modified without updating the PCR measurements, the TPM chip will refuse to release the decryption key, falling back to the manual recovery passphrase.

---

## Sealing & Unsealing Secrets

You can seal arbitrary secret tokens (API keys, credentials, SSH private keys) directly against your device's PCR measurements:

```bash
# Seal a secret file
sigmaos-tpm seal ~/.ssh/id_ed25519

# Generates id_ed25519.sealed.pub and id_ed25519.sealed.priv

# Unseal secret when needed:
sigmaos-tpm unseal ~/.ssh/id_ed25519.sealed
```

---

## Defensive Installer LUKS Integration

During installation with `sigmaos-installer-tui` or `iso_root/installer/install.sh`, selecting encryption sets up:
1. LUKS2 container formatted with `cryptsetup luksFormat --type luks2`
2. Decrypted mapping opened at `/dev/mapper/cryptroot`
3. Btrfs filesystem created inside the encrypted container with subvolumes:
   - `@` -> `/` (Root system)
   - `@home` -> `/home` (User data)
   - `@snapshots` -> `/.snapshots` (Btrfs recovery snapshots)
   - `@var_log` -> `/var/log` (System logs, excluded from rollbacks)
