> [!NOTE]
> [#103: SSH Brute-Force Detection for Centralized Logs](https://request.op-bit.nz/Ticket/Display.html?id=103)

## Design Decisions

### Time window: 5 Minutes

5 minutes time window will be used. This is important because SSH brute force attacks normally within a saw period. Any shorter might leave to false positives from users who may mistyped their passwords multiple times. A possible problem is that if someone was doing a slow attack over a long period, it's unlikely that's detected.

### Warning threshold: 6 failed attempts

I've picked 6 failed attempts as 6 failed attempts across all hosts within 5 minutes is beginning to look more like an attack rather than a user failing to login. Hopefully the threshold also reduces the likelihood of false positives compared to a lower value like 3, while providing earlier visibility than more conservative thresholds such as 8. 

### Critical threshold: 15 failed attempts

15 was primary chosen as it's part of the acceptance criteria "15 failed SSH attempts within the window (e.g. 5 mins) from one IP ,  gives CRITICAL" 15 is a good pick as it's unlikely to be caused by normal users, including forgotten passwords or occasional typing mistakes.  

### Aggregation method across hosts

Failed SSH login attempts will be aggregated by the source IP address across all monitored hosts within the detection window.
**ADD MORE HERE**


### Log parsing approach and assumptions

