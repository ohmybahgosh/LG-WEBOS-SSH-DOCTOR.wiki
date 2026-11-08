# Security and what it changes

SSH Doctor runs as root and changes how SSH logs in, so here's exactly what it touches.  The same list is in [SECURITY.md](https://github.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/blob/main/SECURITY.md).

## What it reads

- The Homebrew Channel's SSH, telnet and failsafe switches in `/var/luna/preferences`
- `/home/root/.ssh/authorized_keys`
- `/etc/shadow`, only to see whether root has a password
- `/proc`, to see which SSH servers run and on which ports
- The TV's own SSH host keys in `/var/lib/webosbrew/sshd`
- webOS's system log, for SSH logins

## What it changes, only when you press a button

| What | Where | Undo |
|---|---|---|
| The keys file and its permissions | `/home/root/.ssh` | Backups next to it, **Undo a change** |
| The SSH and telnet switches | `/var/luna/preferences` | The opposite button |
| Root's password | A copy of `/etc/shadow` in `/tmp/ssh-doctor`, bind-mounted over the real one | **Remove my password** |
| Your SSH settings | `/var/lib/webosbrew/ssh-doctor` | **Reset to Homebrew Channel defaults** |
| One startup script | `/var/lib/webosbrew/init.d/60-ssh-doctor` | **Reset to Homebrew Channel defaults** |
| The TV's host keys, when broken or when you ask | `/var/lib/webosbrew/sshd` | A backup folder next to it |

It restarts only the Homebrew Channel's `dropbear`.  Open sessions stay connected.

## What it never does

- Write to system partitions or the Homebrew Channel's own files
- Change another SSH server than the Homebrew Channel's
- Turn telnet off unless you ask
- Download anything, or send anything anywhere
- Store or send a password: only a SHA-512 crypt hash, kept in `/var/lib/webosbrew/ssh-doctor/root.hash`, readable by root only
- Leave you with no way in: keys only won't turn on without a key, a port change keeps the old port open until you keep the new one, and if dropbear won't start with your settings it's started the Homebrew Channel's usual way instead

## The pairing page

Opens no port except the pairing page (28622, or the next free one up to 28631), and only while its screen is open on the TV.  See [[Set up a key]] for how it's protected.

## Reporting a problem

Please report security problems [privately](https://github.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/security/advisories/new), not in a public issue.

## Checking a download

Every release has `SHA256SUMS`.  Put it next to the IPK and run `sha256sum -c SHA256SUMS`.
