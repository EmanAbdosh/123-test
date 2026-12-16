That actually makes sense — earlier, the raw event you pasted showed the account/service info sitting inside the **`message`** field as block text ("Service Name: DC01$"), not necessarily broken out into a clean `winlog.event_data.ServiceName` field in this index's mapping. So filtering on that exact field name may be searching a field that's empty/unmapped here, even though the data exists in `message`.

**Switch to a full-text search on the message field instead:**

```kql
event.code : 4769 and message : "DON_SHORT"
```

And fix the time range properly this time — click the date picker and set it explicitly to **today (Dec 16), last 2 hours**, don't leave it on Dec 15.

Paste what comes back. If that still returns nothing, try without the event.code filter at all, just:
```kql
message : "DON_SHORT"
```
to see if the account name appears anywhere in today's logs — that tells us whether it's a field-naming problem or the event genuinely isn't there.
