Good — that actually answers the question cleanly: it fails the same way with `smbclient.py` (a completely different protocol path from `wmiexec`), with the correct username `labuser`. So this rules out "WMI/DCOM-specific issue" — it's a genuine NTLM-over-SMB rejection, every time, regardless of tool.

That points toward explanation #1 from before: **CLIENT01 likely has an NTLM restriction policy** blocking incoming NTLM network authentication — which would reject *any* hash, even a perfectly correct one, while still letting `labuser` log in normally with a password locally (which `net user` showed as fine).

**Let's confirm that theory. On CLIENT01, PowerShell as Administrator:**
```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0" -Name "RestrictReceivingNTLMTraffic" -ErrorAction SilentlyContinue
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name "LmCompatibilityLevel" -ErrorAction SilentlyContinue
```

**Also, to isolate hash vs. general network auth, test if the same account works with the actual *password* over SMB (not the hash):**
```bash
smbclient.py labuser:'P@ssw0rd'@192.168.56.11
```

If the **password** version works but the **hash** version keeps failing, that's strong confirmation CLIENT01 is specifically rejecting NTLM hash-based auth (by policy), not rejecting the account. If the password version *also* fails, then `P@ssw0rd` might not actually be `labuser`'s real current password, and we're chasing the wrong thing entirely.

Paste all outputs — this should finally tell us which of the two real possibilities we're dealing with.
