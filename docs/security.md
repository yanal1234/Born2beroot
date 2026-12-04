# Security configuration

This page records the personal server's security controls.

## SSH

Reported controls:
- OpenSSH Server enabled.
- Public-key authentication using Ed25519.
- Direct root SSH login disabled.
- Password authentication disabled after successful key-login testing.

Inspect effective settings:

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication)'
```

## UFW

Inspect current firewall policy and rules:

```bash
sudo ufw status verbose
sudo ufw status numbered
```

Do not publish a claim that a port is the only allowed port unless the current firewall output confirms it.

## Fail2ban

Reported SSH jail values:
- `maxretry = 5`
- `findtime = 600`
- `bantime = 600`

Verify the live jail:

```bash
sudo fail2ban-client status sshd
```

## Automatic updates

Inspect the unattended-upgrades service and configuration:

```bash
systemctl status unattended-upgrades --no-pager
```

Never commit private keys, passwords, tokens, or unredacted authentication logs.
