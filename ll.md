No real wordlist file exists — those are just hashcat's rule/mask files, not an actual password list. Nothing in `/usr/share/wordlists/` either.

Two options, and either is fine for the report (a "0 cracked, here's why" result is a legitimate finding too — BadBlood generates randomized passwords, so don't expect a crack):

**Option A — try to download the real rockyou.txt (needs internet):**
```bash
wget https://raw.githubusercontent.com/brannondorsey/naive-hashcat/master/rockyou.txt -O ~/Desktop/rockyou.txt
```
If that fails (no internet access, like Kali had in earlier labs), we go to Option B.

**Option B — build a small custom wordlist** (faster, and defensible for a lab report — you're testing whether these specific accounts use weak/common passwords, not doing a real-world crack):
```bash
cat << 'EOF' > ~/Desktop/custom_wordlist.txt
Password1
Password123
Welcome1
spr320
Summer2026
shimtoa2024!
NewPass123!
Passw0rd!
Spring2026!
P@ssw0rd
EOF
```

Try Option A first and paste the result. If it fails or times out, tell me and we'll run hashcat against the custom list from Option B instead — either way we get a documented result (cracked or not) to put in the report.
