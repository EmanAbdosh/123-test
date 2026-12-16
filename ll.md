That's the issue — you reset the password to `NewPass123!` on DC01, but then ran `GetUserSPNs.py` with the **old** password `shimtoa2024!` still in the command. Of course it fails now — that password isn't valid anymore (it may not have been even before the reset, but now it's definitely not).

**Retry with the new password:**
```bash
GetUserSPNs.py spr320.test/Administrator:'NewPass123!' -dc-ip 192.168.56.10 -request -outputfile kerberoast_hashes.txt
```

Paste the output. If this works, you should see a list of SPN accounts print to the screen (matching what you saw earlier — `MORGAN_OSBORNE`, `BRITNEY_HUBER`, etc.) and `kerberoast_hashes.txt` should then actually exist with content starting `$krb5tgs$23$...`.

If it *still* fails with the same invalid-credentials error, that would point to something else entirely (e.g. clock skew between Ubuntu and DC01 — Kerberos/LDAP auth is time-sensitive) and we'd check that next rather than guessing at more passwords.
