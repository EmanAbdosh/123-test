`STATUS_LOGON_FAILURE` here specifically means the NTLM handshake itself rejected the hash — that's different from the `rpc_s_access_denied` you got earlier (which was an *authorization* problem after a successful logon). This looks like the credential itself isn't being accepted.

A few real possibilities, and let's check the simplest one first — **local account lockout**. CLIENT01's local lockout policy is separate from the domain's (which you confirmed earlier has threshold 0) — given how many password attempts have happened today, `labuser` may have gotten locked out *locally* on CLIENT01 without us checking.

**On CLIENT01, PowerShell as Administrator:**
```powershell
net user labuser
```
Look specifically at the "Account active" line and any lockout-related field.

**Also, let's isolate whether this is a WMI/DCOM-specific issue or the hash itself, using a simpler protocol first:**
```bash
smbclient.py -hashes aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42 labuser@192.168.56.11
```
This just tests basic SMB auth with the hash — if this also fails with LOGON_FAILURE, the hash/account itself is the problem (lockout, or the hash is stale from a password change we're not aware of). If this succeeds but `wmiexec` still fails, it's specifically a WMI/DCOM permission issue, and we'd check `labuser`'s local admin group membership instead.

Paste both outputs — `net user labuser` first and the `smbclient.py` attempt — before we guess further.
