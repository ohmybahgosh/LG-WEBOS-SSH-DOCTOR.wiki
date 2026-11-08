# The check

Opening the app shows, in plain words, everything that decides whether you can log in.  Problems come first, in red, each with the button that fixes it.  Tips come after.

![The check, on a TV whose keys file needs fixing](https://raw.githubusercontent.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/main/assets/screenshots/tv-messy.png)

## What it looks at

- **The SSH switch** in the Homebrew Channel, and whether its SSH server (dropbear) is actually running and listening on the port.
- **Every SSH server on the TV:** the Homebrew Channel's dropbear, Entware's OpenSSH or dropbear, Developer Mode's on port 9922, or anything else, and whether another program has taken the SSH port.
- **Password login:** the default `alpine`, your own password, or off.
- **`/home/root/.ssh/authorized_keys`:** how many keys can log in, and whether the file has Windows line endings, hidden characters, a key wrapped across lines, a PuTTY-format key or a private key pasted by mistake.
- **Permissions** on the file, the `.ssh` folder and `/home/root`.  SSH ignores a keys file that other users could write to.
- **The TV's own SSH keys** (host keys).  An empty one stops dropbear from starting at all.
- **Telnet,** your way back in if SSH breaks, and whether the Homebrew Channel is in **failsafe mode**.
- **The TV's IP address,** the exact command to log in with, and the TV's key fingerprint.
- **Failed logins** in the TV's own log.

## Problems

| On screen | What it means | Fix |
|---|---|---|
| SSH is off | The Homebrew Channel's SSH switch is off and nothing listens on the port | **Turn SSH on now** |
| SSH is on but not running | The switch is on, but dropbear isn't listening | **Turn SSH on now**, then check the host keys |
| Another program has the SSH port | Something else is listening where SSH should be | See which in **SSH servers on this TV**, or move SSH with **SSH port** |
| No way in | Password login is off and no key is usable | **Go back to password login** |
| Keys only, but no keys | Keys only is on and the keys file is empty or broken | **Go back to password login** |
| A private key is in the keys file | Someone pasted the wrong half.  That key is no longer secret | **Fix my keys file**, then make a new key pair |
| Keys file needs fixing | Line endings, hidden characters, a wrapped or PuTTY-format key | **Fix my keys file** |
| A key can't be read | A line that isn't a key at all | **Fix my keys file** moves it aside |
| Permissions | Owner or permissions SSH won't accept | **Fix my keys file** |
| The TV's SSH key is broken | An empty host key file | **Repair the TV's SSH keys** |
| Settings not applied | SSH was restarted without your [[SSH settings]] | **Put my settings back** |
| Failsafe mode | The Homebrew Channel started in failsafe mode, so its startup was skipped | Restart the TV once.  If it keeps coming back, something in its startup is crashing |
| Homebrew Channel missing | There's no Homebrew Channel, so no SSH server to fix | Root the TV and install it first |

## Tips

- **Default password:** `alpine` still works.  Anyone on your network who knows that can log in.  Set your own password or add a key.
- **SSH will be off after a restart:** it's running now, but the Homebrew Channel's switch is off.
- **Trying a new port:** the old port stays open until you keep the new one.  See [[SSH settings]].
- **Failed logins:** five or more failed tries recently.  See **Login history** in [[More tools]].
- **Other SSH servers:** listed, never changed.
- **Telnet is off:** good once SSH works, but it was your way back in.

## Checking the fingerprint

The first time you log in, or after the TV's keys change, your computer shows a fingerprint like `SHA256:...`.  Compare it with the one on the main screen.  If they match, it's the TV.
