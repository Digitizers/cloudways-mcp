# Pinned CA bundle: one-time setup

> **Setup for people, kept outside the published skill.** The skill's `references/workflows-maintenance.md` explains why the header check uses a pinned copy of Mozilla's public roots. These are the commands, for the user to run.

Put the bundle beside `headers.txt`. Check it against **the digest recorded here**, not one fetched beside the file:

```
sha256  f66dff1bdf8f96060b8177976f8b7d9254bc89bc4db933d769f7384d28480bc9
        Mozilla certificate data as of Thu Aug 13 03:12:01 2026 GMT, 188 900 bytes
```

```bash
umask 077; mkdir -p ~/.config/cloudways-mcp && cd ~/.config/cloudways-mcp
curl -q -sS -o cacert.pem.new https://curl.se/ca/cacert-2026-08-13.pem
[ "$(shasum -a 256 cacert.pem.new | cut -d' ' -f1)" = f66dff1bdf8f96060b8177976f8b7d9254bc89bc4db933d769f7384d28480bc9 ] && mv -f cacert.pem.new cacert.pem && echo OK || { echo 'digest MISMATCH against the value recorded in this repository - not installed'; rm -f cacert.pem.new; }
```
