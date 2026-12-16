`impacket-GetUserSPNs` not existing means impacket's scripts either aren't installed, or are installed but not on PATH — same pattern as the `bloodhound-python` issue from Assignment 3. Let's check before installing anything blind.

**Step 1 — check if impacket is installed at all (just not the console-script wrapper):**
```bash
pip3 show impacket
```
and
```bash
find ~ -iname "GetUserSPNs.py" 2>/dev/null
```

Paste both outputs. If `pip3 show impacket` returns version info, it's installed but the scripts might be under a different name or path (common with impacket — the raw script is often `GetUserSPNs.py`, not `impacket-GetUserSPNs`). If `find` turns up a path like `~/.local/lib/python3.x/site-packages/impacket/examples/GetUserSPNs.py`, we can run it directly with `python3 <path>`.

If neither finds anything, it's not installed, and we'll install it cleanly with pipx (same pattern that worked for `bloodhound-python` earlier):
```bash
sudo apt install pipx -y
pipx ensurepath
pipx install impacket
```
then open a **new terminal** (don't reuse this one — PATH won't update in the current shell) and retry.

Run Step 1 first and tell me what comes back — no point installing if it's already there under a different name.
