# Server Administration Scripts

This directory is intended for shell scripts that automate common Debian server administration tasks.

The objective is to reduce repetitive manual work, simplify maintenance, and improve server administration.

## Planned Scripts

The following scripts are potential additions to this project.

| Script | Purpose |
|---|---|
| `system-info.sh` | Display system and hardware information |
| `server-status.sh` | Check important system services |
| `security-check.sh` | Inspect SSH, firewall, and Fail2ban status |
| `update-system.sh` | Update APT package information and packages |
| `disk-usage.sh` | Display filesystem and disk usage |
| `backup.sh` | Automate backups of selected directories |

These are planned examples, not scripts currently included in the repository.

## Script Requirements

Every script should:

1. Have a clear purpose.
2. Be tested on the target Debian system.
3. Handle errors appropriately.
4. Avoid hard-coded passwords and credentials.
5. Avoid destructive operations without confirmation.
6. Use clear output messages.
7. Include comments for important operations.

## Running Shell Scripts

After adding and reviewing a script, make it executable:

```bash
chmod +x script-name.sh
```

Run it:

```bash
./script-name.sh
```

If administrative privileges are required:

```bash
sudo ./script-name.sh
```

## Shell Script Best Practices

Use a Bash shebang:

```bash
#!/usr/bin/env bash
```

For scripts that should stop when a command fails and handle unset variables:

```bash
set -euo pipefail
```

Use meaningful variable names and quote variables:

```bash
USERNAME="yaabed"

echo "Checking user: $USERNAME"
```

Avoid embedding passwords, private keys, or other secrets directly in scripts.

## Future Automation

Potential automation improvements include:

- Scheduled system health checks.
- Disk space monitoring.
- Service availability checks.
- Security status reports.
- Automated backups.
- Log inspection.
- Package update reports.

Scripts will be documented here after they have been implemented and tested.
