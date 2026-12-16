Based on your 62-page Assignment 3 report, you have already completed much of the infrastructure needed for the optional lab. **You do not need to start from scratch or create new VMs.**

## **1. What you already have**

| Component        | Your configuration  | Status    |
| ---------------- | ------------------- | --------- |
| Domain           | spr320.test         | Completed |
| DC01             | Windows Server 2022 | Completed |
| DC01 IP          | 192.168.56.10       | Completed |
| CLIENT01         | Windows 11          | Completed |
| CLIENT01 IP      | 192.168.56.11       | Completed |
| Ubuntu           | Linux VM            | Completed |
| Active Directory | Installed           | Completed |
| BadBlood         | Installed           | Completed |
| BloodHound CE    | Installed           | Completed |
| Elastic Agent    | Both Windows VMs    | Completed |
| Sysmon           | Both Windows VMs    | Completed |
| Atomic Red Team  | CLIENT01            | Completed |
| VECTR            | Ubuntu              | Completed |

Your report confirms the environment on page 51 and the successful enrollment of both Windows machines in Elastic on pages 14–15.&#x20;

Assignment 3 s.pdf

Assignment 3 s.pdf



## **2. What you still need for the optional lab**

| Task                  | Previous evidence             | Remaining work                           |
| --------------------- | ----------------------------- | ---------------------------------------- |
| NTLM                  | Authentication infrastructure | Verify and analyze                       |
| Pass-the-Hash         | Not demonstrated              | Exercise evidence                        |
| Password hashing      | Not documented                | New exercise                             |
| Password dictionaries | Not documented                | New exercise                             |
| Password spraying     | Pages 28–35                   | Detection verification                   |
| Kerberos              | Pages 44–45                   | Verify normal authentication             |
| SPN                   | Not sufficiently documented   | Configuration review                     |
| Kerberoasting         | Pages 36–45                   | Detection analysis and exercise evidence |
| Elastic monitoring    | Pages 8–19                    | Verify current status                    |
| Optional lab report   | Not completed                 | Write after testing                      |

Your report honestly states that the password spraying events could not be definitively linked to your tests and that successful Kerberoasting could not be confirmed. We should preserve that distinction rather than count those exercises as completed.&#x20;

Assignment 3 s.pdf

Assignment 3 s.pdf



## **3. Phase 1 — Verify your existing setup**

Start DC01, CLIENT01 and Kali. Start Ubuntu if you need VECTR or your existing browser session for Elastic.

### **Step 1 — DC01**

Open PowerShell as Administrator.

```
hostname
ipconfig
Get-ADDomain | Select DNSRoot,NetBIOSName
Get-Service NTDS,DNS,KDC
Get-Service *elastic*,*sysmon*
```

**Expected:** Active Directory, DNS, Kerberos, Elastic Agent and Sysmon are running.

📸 **OptionalLab_01_DC01_Verification.png**

### **Step 2 — CLIENT01**

Open PowerShell.

```
hostname
ipconfig
whoami
$env:USERDNSDOMAIN
(Get-CimInstance Win32_ComputerSystem).Domain
```

Then run:

```
Test-ComputerSecureChannel -Verbose
nslookup dc01.spr320.test
w32tm /query /status
```

These commands check domain membership, the computer's trust relationship, DNS and time synchronization.

This is particularly important because your Assignment 3 report identified domain authentication and security context errors.

📸 **OptionalLab_02_CLIENT01_Verification.png**

### **Step 3 — Check security monitoring**

Run on both DC01 and CLIENT01:

```
Get-Service *elastic*,*sysmon*
Get-MpComputerStatus | Select AntivirusEnabled,RealTimeProtectionEnabled
```

Keep Defender enabled. Your previous report mentions that you temporarily added an antivirus exclusion, so check that your normal security settings have been restored.

📸 **OptionalLab_03_Security_Monitoring.png**

## **4. Phase 2 — Password hashing and dictionary experimentation**

Your professor specifically asks you to experiment with different dictionaries. We can demonstrate the basic concepts using invented passwords that are not connected to any real accounts.

**VM: Kali Linux**

### **Step 4 — Create your working folder**

```
mkdir -p ~/OptionalLab
cd ~/OptionalLab
```

### **Step 5 — Generate sample hashes**

```
printf 'apple' | sha256sum
printf 'Apple123' | sha256sum
printf 'Purple-Cloud-Train-82' | sha256sum
```

`sha256sum` generates a SHA-256 hash of the supplied text.

Notice that each hash has the same length even though the passwords have different lengths.

📸 **OptionalLab_04_Password_Hashes.png**

### **Step 6 — Create two sample dictionaries**

```
printf '%s\n' apple banana orange > dictionary1.txt
```

```
printf '%s\n' Apple123 Banana123 Orange123 > dictionary2.txt
```

Display them:

```
cat dictionary1.txt
cat dictionary2.txt
wc -l dictionary1.txt dictionary2.txt
```

The first dictionary contains simple words. The second contains words with numbers and capital letters.

📸 **OptionalLab_05_Dictionary_Comparison.png**

### **Step 7 — Compare sample password hashes**

```
printf 'apple' | sha256sum
printf 'apple' | sha256sum
printf 'Apple' | sha256sum
```

The first two hashes match. The third is different because hashing is case-sensitive.

📸 **OptionalLab_06_Hash_Comparison.png**

This demonstrates basic hashing and dictionary concepts. It does not replace the professor's complete John Strand password-cracking exercise.

## **5. Phase 3 — Password spraying detection**

You already have failed authentication events from Assignment 3. We can investigate those rather than repeat all your previous troubleshooting.

### **Step 8 — Check failed authentication events**

**VM: DC01**

PowerShell as Administrator:

```
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4625
} -MaxEvents 10 | Format-List TimeCreated,Id,Message
```

Event 4625 means a failed logon.

📸 **OptionalLab_07_Failed_Logon_Events.png**

### **Step 9 — Check Elastic**

Open Elastic → Discover.

Enter this KQL query:

```
event.code:"4625"
```

Add these columns where available:

- `@timestamp`
- `host.name`
- `user.name`
- `source.ip`
- `event.code`

Look for multiple accounts experiencing failed authentication from the same source within a short period.

📸 **OptionalLab_08_Password_Spray_Analysis.png**

Your previous report counted 30, 33 and 34 failed authentication events over seven days. This time, focus on the timestamps and account names rather than only the total number.

## **6. Phase 4 — NTLM and Pass-the-Hash**

### **Step 10 — Check NTLM authentication events**

**VM: DC01**

```
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4776
} -MaxEvents 10 | Format-List TimeCreated,Id,Message
```

Event 4776 records credential validation using NTLM.

📸 **OptionalLab_09_NTLM_Authentication.png**

### **Step 11 — Analyze NTLM in Elastic**

```
event.code:"4776"
```

Also investigate successful NTLM logons:

```
event.code:"4624" AND winlog.event_data.AuthenticationPackageName:"NTLM"
```

📸 **OptionalLab_10_NTLM_Elastic.png**

For your report, explain that Pass-the-Hash uses a password hash as authentication material instead of knowing the original password.

NTLM events can support an investigation, but they do not independently prove that Pass-the-Hash occurred.

## **7. Phase 5 — Kerberos and SPN**

### **Step 12 — Verify Kerberos**

**VM: DC01**

```
Get-Service KDC
```

**VM: CLIENT01**

```
whoami
klist
```

| Command           | Meaning                                           |
| ----------------- | ------------------------------------------------- |
| `Get-Service KDC` | Checks the Kerberos service                       |
| `whoami`          | Displays the current account                      |
| `klist`           | Displays Kerberos tickets for the current session |

📸 **OptionalLab_11_Kerberos_Tickets.png**

### **Step 13 — Verify an existing SPN**

**VM: DC01**

```
setspn -L DC01
```

SPN means Service Principal Name. It identifies a service in Active Directory so Kerberos can authenticate access to that service.

📸 **OptionalLab_12_SPN_Configuration.png**

### **Step 14 — Investigate Kerberos authentication**

**VM: DC01**

```
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4768,4769
} -MaxEvents 10 | Format-List TimeCreated,Id,Message
```

| Event ID | Meaning                           |
| -------- | --------------------------------- |
| 4768     | Ticket Granting Ticket requested  |
| 4769     | Kerberos service ticket requested |

📸 **OptionalLab_13_Kerberos_Events.png**

## **8. Phase 6 — Kerberoasting detection**

In Elastic Discover, run:

```
event.code:"4769"
```

Then investigate SPN changes:

```
event.code:"5136" AND winlog.event_data.AttributeLDAPDisplayName:"servicePrincipalName"
```

The second query looks for changes to SPNs in Active Directory.

📸 **OptionalLab_14_Kerberos_Detection.png**

These are indicators to investigate, not automatic proof of a successful Kerberoasting attack.

## **9. Complete screenshot checklist**

**Screenshot tracker**

0 / 14

Figure 1. DC01 verification

Figure 2. CLIENT01 verification

Figure 3. Security monitoring

Figure 4. Password hashes

Figure 5. Dictionary comparison

Figure 6. Hash comparison

Figure 7. Failed logon events

Figure 8. Password spraying analysis

Figure 9. NTLM authentication

Figure 10. NTLM Elastic logs

Figure 11. Kerberos tickets

Figure 12. SPN configuration

Figure 13. Kerberos events

Figure 14. Kerberos detection

## **10. Is this enough to finish the entire lab?**

Not completely. These commands cover environment verification, basic hashing experiments, authentication monitoring and defensive analysis.

Your professor also explicitly requires practical password cracking, password spraying, SPN setup and successful credential attack demonstrations. For the credential extraction, cracking and reuse portions, use the instructor-provided controlled exercises and capture their actual results. I can help interpret those results, troubleshoot general environment problems and prepare your report.

**Start with Steps 1–3.** Because of the authentication problems documented in your Assignment 3 report, I want to 




















dffffffffffffffffffffffff


ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff



Your first screenshot is correct. The second screenshot shows zero Kerberos tickets because you are logged in using a local account rather than a domain account.

## **Step 12 — Screenshot verification**

| Check                  | Result           | Status             |
| ---------------------- | ---------------- | ------------------ |
| Kerberos service (KDC) | Running          | Correct            |
| Current user           | client01\labuser | Local account      |
| Cached tickets         | 0                | Needs verification |

Save your existing screenshots as:

- `OptionalLab_11A_KDC_Service.png`
- `OptionalLab_11B_Local_Account_No_Tickets.png`

Keep both because they demonstrate the difference between a running Kerberos service and a local user session.

## **Step 12.1 — Verify domain connectivity**

**VM: CLIENT01**

Open PowerShell as Administrator and run these commands separately:

```
Test-ComputerSecureChannel -Verbose
```

```
nslookup dc01.spr320.test
```

```
w32tm /query /status
```

The first command checks the domain trust relationship, the second checks DNS resolution, and the third checks time synchronization.

The expected result for the first command is `True`.

📸 **Save as:** `OptionalLab_11C_Domain_Connectivity.png`

## **Step 12.2 — Check Kerberos as a domain user**

On CLIENT01, switch users and sign in using an existing authorized domain user account rather than the local `labuser` account.

Open a normal PowerShell window and run:

```
whoami
klist
```

📸 **Save as:** `OptionalLab_11D_Domain_Kerberos_Tickets.png`

**Do not reinstall anything or change your domain configuration yet.** Zero tickets in your local account session does not mean Kerberos is broken.

Send me the results of Step 12.1 first.


xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx


Your first screenshot is correct. The second screenshot shows zero Kerberos tickets because you are logged in using a local account rather than a domain account.

## **Step 12 — Screenshot verification**

| Check                  | Result           | Status             |
| ---------------------- | ---------------- | ------------------ |
| Kerberos service (KDC) | Running          | Correct            |
| Current user           | client01\labuser | Local account      |
| Cached tickets         | 0                | Needs verification |

Save your existing screenshots as:

- `OptionalLab_11A_KDC_Service.png`
- `OptionalLab_11B_Local_Account_No_Tickets.png`

Keep both because they demonstrate the difference between a running Kerberos service and a local user session.

## **Step 12.1 — Verify domain connectivity**

**VM: CLIENT01**

Open PowerShell as Administrator and run these commands separately:

```
Test-ComputerSecureChannel -Verbose
```

```
nslookup dc01.spr320.test
```

```
w32tm /query /status
```

The first command checks the domain trust relationship, the second checks DNS resolution, and the third checks time synchronization.

The expected result for the first command is `True`.

📸 **Save as:** `OptionalLab_11C_Domain_Connectivity.png`

## **Step 12.2 — Check Kerberos as a domain user**

On CLIENT01, switch users and sign in using an existing authorized domain user account rather than the local `labuser` account.

Open a normal PowerShell window and run:

```
whoami
klist
```

📸 **Save as:** `OptionalLab_11D_Domain_Kerberos_Tickets.png`

**Do not reinstall anything or change your domain configuration yet.** Zero tickets in your local account session does not mean Kerberos is broken.

Send me the results of Step 12.1 first.
