That explains everything. **DC01's query worked perfectly** — `Administrator` is a real domain account, and it found a real list of Kerberoastable targets (BadBlood-seeded service accounts with SPNs: `MORGAN_OSBORNE`, `BRITNEY_HUBER`, `RON_CARVER`, `MAMIE_WALLACE`, `MITCHELL_DAVIS`, `ROBT_HURST`, `SHERRY_MICHAEL`, `STEFANIE_FINLEY`).

**CLIENT01 failed because `labuser` is a local CLIENT01 account, not a domain account** (`whoami /upn` confirms it: "not a domain user"). That's not a bug to fix — it just means CLIENT01 can't run AD queries unless you're logged in as a domain user there. For Kerberoasting itself, this doesn't matter: we'll run the actual attack from Ubuntu using domain credentials, same as DC01 just proved works.

## Next step — request the TGS ticket (this is the actual attack)

On **Ubuntu**, run:
```bash
impacket-GetUserSPNs spr320.test/Administrator:'shimtoa2024!' -dc-ip <DC01_IP> -request -outputfile kerberoast_hashes.txt
```
Replace `<DC01_IP>` with DC01's actual IP (whatever it is in this environment — `192.168.56.10` was from a different session, don't assume it's the same here). Use whatever Administrator password actually works now.

This should list all the SPN accounts (matching what you just saw) and — because of `-request` — pull a crackable Kerberos ticket hash for each.

Paste the output once you run it, especially confirming whether `kerberoast_hashes.txt` actually got populated (`cat kerberoast_hashes.txt` to check) — I want to see a real `$krb5tgs$23$...` hash before we move to cracking it. If Ubuntu doesn't have `impacket-GetUserSPNs` installed, tell me that too rather than me assuming it's there.
