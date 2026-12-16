No — the Ubuntu version itself wouldn't cause this. `impacket` is just Python, and NTLM authentication works the same regardless of which Linux distro is running it. Ubuntu 24.04 isn't a likely culprit here.

More plausible explanations for `STATUS_LOGON_FAILURE` specifically:

1. **An NTLM restriction policy on CLIENT01** — Windows 11 can have "Network security: Restrict NTLM" policies that block incoming NTLM authentication (which is exactly what pass-the-hash relies on) while still allowing normal interactive/Kerberos logons. This would explain why the account works fine locally but rejects hash-based network auth specifically.

2. **SMB signing requirements** — if CLIENT01 requires SMB signing and the impacket version/config isn't negotiating it correctly, you can get an auth-looking failure that's really a protocol mismatch.

3. Less likely, but possible: the hash is stale somehow despite the Dec 15 password-set date lining up — worth ruling out last.

I'm genuinely not certain which of these it is without more data — that's exactly why the `smbclient.py` test matters: it's a different protocol path than `wmiexec`/DCOM, so it'll help tell us if this is "the hash/NTLM itself is rejected everywhere" vs. "something specific to how wmiexec connects."

Run this now and paste the exact output:
```bash
smbclient.py -hashes aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42 labuser@192.168.56.11
```

That result will actually narrow this down instead of us guessing further.
