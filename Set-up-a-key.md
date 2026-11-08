# Set up a key

A key is safer than a password and means you never type one.  SSH Doctor adds one with a short pairing code, so nobody has to copy keys onto the TV by hand.

<p><img src="https://raw.githubusercontent.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/main/assets/screenshots/tv-pair.png" width="70%" alt="The TV's pairing screen"> <img src="https://raw.githubusercontent.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/main/assets/screenshots/pair-phone.png" width="24%" alt="The pairing page on a phone"></p>

## Steps

1. On the TV, choose **Set up a key**.  It shows a QR code, an address like `http://192.168.1.50:28622` and a code like `K7F-3QX`.
2. On the computer or phone you'll log in from, scan the QR code or type the address, and enter the code.  It needs to be on the same home network as the TV.
3. Either:
   - **Send a key you already have:** paste or pick your public key (the file ending in `.pub`, like `~/.ssh/id_ed25519.pub`), or
   - **Make a new key:** your browser makes a key pair and saves the private key to your device.  Keep that file safe.  It never leaves your device.
4. The TV shows the key's fingerprint.  Check it matches the one on the page, then press **OK** on the remote.
5. The page shows how to log in from Mac, Linux, Windows or PuTTY, or how to add the key to a phone app like Termius.

## After the key is added

The page also offers:

- a ready-made `~/.ssh/config` entry, so `ssh lgtv` just works
- the TV's `known_hosts` lines, so the first login doesn't ask about the fingerprint
- a Windows Terminal profile
- how to copy files with SFTP and `scp`

**Heads up:** once a key is in `authorized_keys`, the Homebrew Channel turns the `alpine` password off at the next restart.  Make sure the key works before you restart.  If you'd rather keep a password too, set your own in [[SSH settings]].

## Using a new key on a computer

If the browser made the key, it's saved to your downloads as `lgtv_ed25519`.  The page shows the exact commands for your system, but on Mac or Linux it comes down to this:

```sh
mv ~/Downloads/lgtv_ed25519 ~/.ssh/
chmod 600 ~/.ssh/lgtv_ed25519
ssh -i ~/.ssh/lgtv_ed25519 root@192.168.1.50
```

On Windows, PowerShell's built-in OpenSSH works the same way (the page shows the `icacls` line that locks the file down).  For PuTTY, load the key into PuTTYgen and save it as a `.ppk`.

## How the pairing page stays safe

- It only runs while that screen is open on the TV, on port 28622 (or the next free one up to 28631).
- It closes after one key, after 5 minutes, or when the screen closes.
- It needs the code on the TV.  Five wrong codes get a new code, and three rounds of that close the page.
- Nothing is added until you press **OK** on the remote.
- It takes public keys only.  A private key sent by mistake is refused, and any `authorized_keys` options sent with a key are dropped.
- Keys made in the browser use [TweetNaCl](https://tweetnacl.js.org) and the browser's own random numbers, and come out in OpenSSH's format, the same as `ssh-keygen -t ed25519`.

## Keys on this TV

**Keys on this TV** lists each key with its name, fingerprint and when it last logged in.  You can rename a key or remove one.  Removing keeps a backup, so **Undo a change** can put it back.
