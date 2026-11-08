<img src="https://raw.githubusercontent.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/main/webos-app/src/icon160.png" width="80" align="right" alt="">

# LG webOS SSH Doctor

**SSH on your rooted LG TV stopped working?  SSH Doctor finds out why and fixes it from the TV itself, with just the remote.**

It's a TV app for the [webOS Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel).  It runs as root through the Homebrew Channel, not over SSH, so it still works when SSH is completely broken.

## Start here

| I want to... | Read |
|---|---|
| Install it | [[Install]] |
| Know what the main screen is telling me | [[The check]] |
| Fix what it found | [[Repairs]] |
| Log in with a key instead of a password | [[Set up a key]] |
| Set my own password, change the port, or go keys only | [[SSH settings]] |
| See who logged in, or turn telnet off | [[More tools]] |
| Fix things when telnet is the only way in | [[Over telnet]] |
| Look up an error message | [[Troubleshooting]] |
| Know what it changes on my TV | [[Security and what it changes]] |

## Quick answers

- **Default login** on a rooted TV with the Homebrew Channel: user `root`, password `alpine`, port 22.
- **Added a key and now `alpine` doesn't work?**  That's on purpose: the Homebrew Channel turns the password off once a key is in `authorized_keys`.  Open SSH Doctor and choose **Go back to password login**, or see [[Troubleshooting]].
- **"Remote host identification has changed"?**  Check the fingerprint SSH Doctor shows on the main screen, then run `ssh-keygen -R YOUR.TV.IP`.
- **None of these problems needs a factory reset.**

## More

- [[FAQ]]
- [[Development]] for building and testing it yourself
- [Project page](https://ohmybahgosh.dev/ssh-doctor/) on ohmybahgosh.dev
- [Discussions](https://github.com/ohmybahgosh/LG-WEBOS-SSH-DOCTOR/discussions) for questions and ideas
