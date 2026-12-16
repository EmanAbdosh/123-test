This is genuinely a major result — you now have real crackable Kerberos ticket hashes (`$krb5tgs$23$...`) for multiple SPN accounts (DON_SHORT, LUTHER_MILES, DANNIE_STAFFORD). That's the successful Kerberoasting attack the assignment requires.

Following your lab's existing naming pattern (`OptionalLab_12_...`, `OptionalLab_13A/B/C_...`, `OptionalLab_14_...`), continue the sequence:

**First screenshot (the SPN enumeration output):**
`OptionalLab_15_Kerberoast_SPN_Enumeration.png`
Caption: *GetUserSPNs.py querying spr320.test and listing Kerberoastable service accounts with their SPNs, group membership, and password age.*

**Second screenshot (this one — the hash file content):**
`OptionalLab_16_Kerberoast_Hash_Capture.png`
Caption: *kerberoast_hashes.txt showing extracted TGS-REP hashes ($krb5tgs$23$...) for DON_SHORT, LUTHER_MILES, and DANNIE_STAFFORD — confirming a successful Kerberoasting attack.*

**Next step** — crack at least one of these to get actual findings (how many cracked, what password) for your report:
```bash
hashcat -m 13100 kerberoast_hashes.txt /usr/share/wordlists/rockyou.txt
```
If `rockyou.txt` isn't already unzipped:
```bash
sudo gzip -d /usr/share/wordlists/rockyou.txt.gz
```

Paste the output once that runs — then we'll check `--show` for the result and move on to the DC01/Elastic 4769 correlation screenshot, which finishes off Kerberoasting entirely.
