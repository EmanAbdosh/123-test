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
