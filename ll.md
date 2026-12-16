That event is `Administrator` requesting a ticket for `DC01$` (the machine account itself) — that's routine domain activity (e.g. SMB/LDAP service access), not your Kerberoasting attempt. Your attack requested tickets *for* `DON_SHORT`, `LUTHER_MILES`, `DANNIE_STAFFORD` as the **Service Name**, run as `Administrator` (now with the reset password) as the **Account Name**. This event has the right account but wrong service — so it confirms events are flowing, but it's not your evidence yet.

This actually answers the "why empty" question from before, partially: 4769 events exist and auditing works — you were just filtering/looking at the wrong time window or wrong field combination.

**Try this exact query instead, scoped to any of the three roasted accounts as the Service Name:**
```kql
event.code : 4769 and winlog.event_data.ServiceName : "DON_SHORT"
```
or broader, to catch all three at once:
```kql
event.code : 4769 and (winlog.event_data.ServiceName : "DON_SHORT" or winlog.event_data.ServiceName : "LUTHER_MILES" or winlog.event_data.ServiceName : "DANNIE_STAFFORD")
```

Set the time range to **today, last few hours** (not just the last 10 minutes — give it room, timestamps/timezones between Ubuntu and DC01 can be offset). Keep the Data view as whatever showed you this `Administrator@SPR320.TEST` / `DC01$` result just now, since that's clearly the right index.

Paste what comes back. If this specific query returns results, that's your real, correlated Kerberoasting detection — name-worthy and report-ready.
