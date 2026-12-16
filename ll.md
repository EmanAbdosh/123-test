 wmiexec.py -hashes aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42 labuser@192.168.56.11

smbclient.py -hashes aad3b435b51404eeaad3b435b51404ee:e19ccf75ee54e06b6a5907af13cef42 labuser@192.168.56.11



You already have the Kerberos hash capture and Hashcat attempt screenshots. You can finish the Kerberos detection and verification section using DC01 and Elastic.

## **Step 1. Verify Kerberos service**

**Machine:** DC01\
**Open:** PowerShell as Administrator

```
Get-Service KDC
```

Expected result: `Running`.

Screenshot name:\
`OptionalLab_11A_KDC_Service.png`

You already have this screenshot, so do not repeat it.

## **Step 2. Review Kerberos authentication events**

**Machine:** DC01\
**Open:** PowerShell as Administrator

```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768,4769} -MaxEvents 10 | Format-List TimeCreated,Id,Message
```

- 4768 means a Kerberos authentication ticket was requested.
- 4769 means a Kerberos service ticket was requested.

Screenshot name:\
`OptionalLab_23_Kerberos_Event_Verification.png`

## **Step 3. Review Kerberos events in Elastic**

**Machine:** Ubuntu\
**Open:** Elastic → Discover

Enter:

```
event.code:"4769"
```

Select a time range that includes your previous Kerberoasting test. Expand one event to display the account name, service name, timestamp and ticket encryption type.

Screenshot name:\
`OptionalLab_24_Kerberos_Service_Ticket_Analysis.png`

## **Step 4. Review RC4 ticket activity**

In Elastic Discover, enter:

```
event.code:"4769" AND winlog.event_data.TicketEncryptionType:"0x17"
```

RC4 service tickets can be an indicator of Kerberoasting, although their presence alone does not prove an attack.

Screenshot name:\
`OptionalLab_25_Kerberoasting_Detection_Analysis.png`

If there are no results, document that honestly.

## **Step 5. Document the results**

You already have these screenshots:

OptionalLab_15_Kerberoast_SPN_Enumeration.png

OptionalLab_16_Kerberoast_Hash_Capture.png

OptionalLab_17_Hashcat_Kerberoast_Crack_Attempt.png

Your report should distinguish successful ticket capture from unsuccessful password recovery. I can help you verify and document the authentication evidence, but not provide additional credential-cracking or credential-extraction instructions.

**Estimated time for the remaining detection work: 10–15 minutes.** This completes the detection review, not the successful password recovery requirement.
