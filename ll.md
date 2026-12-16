Good catch — internet's fine, that was a **404**, meaning the URL itself is wrong/stale (that exact file path doesn't exist on GitHub anymore), not a connectivity problem. Rather than hunting for the right rockyou URL, let's just go with the custom wordlist — it's actually the better choice for this specific lab anyway, since BadBlood passwords are randomized and won't be in rockyou regardless.

**Step 1 — create the wordlist:**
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

**Step 2 — run hashcat against it:**
```bash
hashcat -m 13100 kerberoast_hashes.txt ~/Desktop/custom_wordlist.txt
```

Paste the output. Expect this to most likely **not crack anything** — that's a fine, legitimate result to report ("tested against common/known passwords, none matched, suggesting BadBlood-generated accounts use randomized non-dictionary passwords"). If you want a guaranteed crack for the report's "findings" section instead, tell me and we can set one of these SPN accounts' password to something from the wordlist on DC01 first, then redo the request — but that's optional, not required by the assignment ("show successful Kerberoasting attack" means successfully extracting the ticket, which you've already done).
