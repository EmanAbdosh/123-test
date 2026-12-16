No problem — let's just check rather than guess.

**On CLIENT01, PowerShell (as Administrator):**
```powershell
Get-ChildItem -Path C:\ -Recurse -Filter "mimikatz.exe" -ErrorAction SilentlyContinue | Select-Object FullName
```

This searches the whole C: drive for it. It might take a minute or two to finish.

Paste the result. If nothing comes back, that's totally fine and actually simpler — we'll pull the hash with `secretsdump.py` from Ubuntu instead (same tool you already have working from Kerberoasting, no new installs needed).
