Good — that settles it, no Mimikatz, so we use **impacket's `secretsdump.py` from Ubuntu** instead. Simpler anyway since it's already installed and working.

**Step 1 — dump CLIENT01's local SAM hashes from Ubuntu.** You'll need local admin credentials on CLIENT01 (likely `labuser`, based on earlier output, or the local Administrator account — whichever you know the password for):

```bash
secretsdump.py labuser:'<PASSWORD>'@<CLIENT01_IP>
```

Replace `<PASSWORD>` with labuser's actual password, and `<CLIENT01_IP>` with CLIENT01's real IP (check with `ipconfig` on CLIENT01 if unsure — don't assume it's the same as any earlier session).

This should print out a list of local accounts with their NTLM hashes, formatted like:
```
Administrator:500:aad3b435b51404eeaad3b435b51404ee:<32-char-hash>:::
```

Paste the output. If it fails with an access/auth error (wouldn't be surprising given today's pattern), paste the exact error and we'll troubleshoot before trying anything else — same approach as Kerberoasting, confirm each step before building on it.
