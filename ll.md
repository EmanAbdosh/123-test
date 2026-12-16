Yes, save this — a `0/50` crack result is a legitimate, reportable finding, not a failure. It directly supports your report's "findings" section: you got real hashes, attempted to crack them against common/known passwords, and documented that BadBlood's randomized passwords resisted a basic dictionary attack. That's a complete, honest result.

**Name it:**
`OptionalLab_17_Hashcat_Kerberoast_Crack_Attempt.png`
Caption: *hashcat run against the 50 captured TGS-REP hashes using a custom wordlist of common/known passwords — 0/50 recovered, consistent with BadBlood's randomized account passwords.*

This now gives you a complete Kerberoasting story: SPN enumeration (15) → hash capture (16) → crack attempt (17). One piece left to fully close it out — **the Elastic detection screenshot, time-correlated to this specific attack**, not just a generic "4769 exists somewhere" check like `OptionalLab_14` was.

**Next step** — on Ubuntu/wherever Elastic is, search:
```kql
event.code : 4769 and host.name : "dc01"
```
but this time set the time range to the last 15–20 minutes (covering when you ran `GetUserSPNs.py`), and look specifically for service ticket requests tied to the accounts you just roasted (`DON_SHORT`, `LUTHER_MILES`, `DANNIE_STAFFORD`). That timestamp match is what turns "Kerberos events exist" into "this specific attack was detected."

Paste what you get and I'll tell you what to name that one — then Kerberoasting is fully done and we move to PTH.
