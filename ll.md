Neither is installed — makes sense, this Ubuntu VM isn't Kali, so the usual wordlist path doesn't apply here.

**Step 1 — install hashcat:**
```bash
sudo apt update
sudo apt install hashcat -y
```

**Step 2 — check if a wordlist exists anywhere already (don't assume rockyou is the only option):**
```bash
find / -iname "rockyou*" 2>/dev/null
ls /usr/share/wordlists/ 2>/dev/null
```

Paste both outputs. If nothing turns up, we'll either download rockyou.txt directly or — faster for this purpose — just make a small custom wordlist containing a few likely candidates (since this is a BadBlood-seeded lab, not a real-world crack, you don't need a huge dictionary to get a documented result). Given you have internet access issues elsewhere in this lab, let's see what's already present before deciding which way to go.
