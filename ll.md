setspn -T spr320.test -Q */*


**Yes! Step 14 is successfully completed.** Your screenshots show both Kerberos event IDs 4768 and 4769.

### **Save your screenshots**

| Picture | Screenshot name                               |
| ------- | --------------------------------------------- |
| First   | `OptionalLab_13A_Kerberos_Event_Query.png`    |
| Second  | `OptionalLab_13B_Kerberos_Ticket_Events.png`  |
| Third   | `OptionalLab_13C_Kerberos_Service_Ticket.png` |

### **What your results mean**

| Result               | Meaning                          |
| -------------------- | -------------------------------- |
| Event 4768           | Ticket Granting Ticket requested |
| Event 4769           | Service ticket requested         |
| Encryption type 0x12 | AES-256 encryption               |
| Failure code 0x0     | Successful request               |
| Client address ::1   | Request originated locally       |

These screenshots confirm normal Kerberos activity. They do not prove that a Kerberoasting attack occurred.

## **Step 15 — Elastic detection verification**

**Machine:** Your main computer, using the Elastic web interface.

Open **Elastic → Discover** and enter this KQL query:

```
event.code: "4768" OR event.code: "4769"
```

Set the time range to **Last 24 hours** and refresh.

**Screenshot name:** `OptionalLab_14_Kerberos_Elastic_Detection.png`

Send me the result.

You can minimize DC01 now. We do not need to change anything on CLIENT01.
Let's focus on Kerberoasting first, then Pass-the-Hash (PtH), without repeating the configuration checks we already completed.

There are a few important issues with the instructions you pasted:

- Your existing SPN screenshot already confirms that SPNs are registered on DC01.
- Event 4769 alone does not prove Kerberoasting occurred.
- Logon type 9 is not a universal indicator of Pass-the-Hash.
- The pasted instructions contain a plaintext password. If it is still active, change it and avoid including it in your report.

## **1. Kerberoasting detection**

**VM:** Ubuntu\
**Application:** Elastic Discover

Replace your current query with:

```
event.code: "4769"
```

Set the time range to **Last 24 hours**.

Expand one matching event and examine these fields:

| Field                                    | Purpose            |
| ---------------------------------------- | ------------------ |
| `winlog.event_data.ServiceName`          | Requested service  |
| `winlog.event_data.TargetUserName`       | Requesting account |
| `winlog.event_data.TicketEncryptionType` | Encryption type    |
| `winlog.event_data.IpAddress`            | Source address     |

Your previous Windows screenshot showed encryption type `0x12`, which means AES-256.

## **2. Pass-the-Hash detection**

We already collected events 4624 and 4776, so we do not need to repeat those checks.

For the actual attack demonstrations, use your professor's controlled lab exercises or supplied attack evidence. I can help interpret the results and document them, but not walk you through extracting credentials, cracking live domain tickets or using stolen hashes to gain remote access.

**Important:** Detection analysis is not a substitute for successful attack evidence if your professor requires it. We should clearly distinguish the two in your report rather than claim an attack succeeded when it has not been verified.
