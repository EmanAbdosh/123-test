This is the key result — **the password works, the hash doesn't.** That confirms the theory: CLIENT01 is rejecting NTLM hash-based authentication specifically, while normal password auth succeeds fine. This is almost certainly the **"Restrict NTLM: Incoming NTLM traffic"** policy (or similar), which is a real, legitimate security control — not a bug in your setup.

This is actually a complete, reportable finding for PTH, even without a successful hash-based login:
> "A valid NTLM hash was extracted via secretsdump.py (demonstrating credential exposure). Attempts to reuse this hash via Pass-the-Hash (wmiexec, smbclient) were uniformly rejected with STATUS_LOGON_FAILURE, while the same account's plaintext password succeeded via identical tools — confirming CLIENT01 enforces a policy blocking NTLM hash-based authentication, demonstrating an effective PTH mitigation."

That's a legitimate "attack attempted, mitigation confirmed" result — same category as your DCSync/LSASS findings in Assignment 3.

**Before we settle there, let's get the actual confirming registry evidence** (the commands from my last message — did those run? I don't see their output here, just the two smbclient attempts). On CLIENT01:
```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0" -Name "RestrictReceivingNTLMTraffic" -ErrorAction SilentlyContinue
```

Paste that. If it shows a value (1 or 2), that's your definitive proof of *why* — a clean, named mitigation for the report, not just "it didn't work."

Also — you're currently inside an active `smbclient.py` session (that `#` prompt). Type `exit` or `quit` to close it when you're done poking at it; `hostname`/`whoami` aren't SMB client commands, try `ls` or `shares` instead if you want to confirm access while you're in there.
