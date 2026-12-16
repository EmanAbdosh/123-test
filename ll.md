Excellent! This is correct. The command worked successfully.

&#x20;Correct VM: DC01

&#x20;Correct account: spr320\administrator

&#x20;SPN verification successful

&#x20;Registered services displayed

**Save this screenshot as:**

`OptionalLab_12_SPN_Configuration.png`

**Figure 12.** Successful verification of registered Service Principal Names on the DC01 domain controller.

## **Step 14 — Kerberos event logs**

**VM: DC01 (stay on the same machine).**

Run the following command in the same PowerShell window:

```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768,4769} -MaxEvents 5 | Format-List TimeCreated,Id,Message
```

This checks existing Kerberos authentication logs.

| Event ID | Meaning                         |
| -------- | ------------------------------- |
| 4768     | Ticket Granting Ticket request  |
| 4769     | Kerberos service ticket request |

**Screenshot name:** `OptionalLab_13_Kerberos_Events.png`

Send me the result. If no events are found, send me that result too.

We are still leaving the CLIENT01 login issue for later.
