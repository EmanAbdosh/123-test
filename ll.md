That error (`data 52e`) is Windows' standard code for **bad username or password** — not a bug, a wrong credential. Being logged in interactively on DC01 as `Administrator` doesn't tell us the password `shimtoa2024!` is still correct; it may have been changed since, or it could be a typo carried over from the Assignment 3 session.

Before retrying blindly — repeated failed attempts could trigger an account lockout if one's configured, and locking out the domain's actual Administrator account would be a real problem. Let's check that first.

**Step 1 — check the domain's lockout policy on DC01 (PowerShell):**
```powershell
Get-ADDefaultDomainPasswordPolicy
```
Look at `LockoutThreshold` — if it's `0`, lockout is disabled and we're safe to try a few passwords. If it's a nonzero number, don't guess at passwords repeatedly.

**Step 2 — verify the actual current password without touching Kerberos.** From Ubuntu, test the credential against SMB only (safer, clearer error):
```bash
pip3 list 2>/dev/null | grep -i netexec
```
or check if it's installed as `nxc` (you used this in Lab 8 before):
```bash
nxc smb 192.168.56.10 -u Administrator -p 'shimtoa2024!'
```
This will clearly say `[+]` (success) or `[-]` (failed) without any lockout risk from Kerberos-specific attempts.

Paste Step 1's `LockoutThreshold` value and Step 2's output. If the password's genuinely wrong, tell me — are you certain `shimtoa2024!` is still the right one for *this* spr320.test environment, or might it have been reset/different from what Assignment 3 used?
