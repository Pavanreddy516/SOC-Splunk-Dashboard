# SOC Dashboard — SPL Queries

## 1. Total Security Events
**Purpose:** Counts all Windows Security events to get overall activity volume
```spl
index=main sourcetype="WinEventLog:Security" | stats count
```

## 2. Failed Logins
**Purpose:** Detects failed login attempts — high count indicates brute force attack
```spl
index=main sourcetype="WinEventLog:Security" EventCode=4625 
| stats count
```

## 3. Successful Logins
**Purpose:** Counts successful logins to establish normal baseline activity
```spl
index=main sourcetype="WinEventLog:Security" EventCode=4624 
| stats count
```

## 4. Privilege Assignments
**Purpose:** Monitors special privilege assignments — detects privilege escalation
```spl
index=main sourcetype="WinEventLog:Security" EventCode=4672 
| stats count
```

## 5. Security Events Over Time
**Purpose:** Shows event volume trends over time — helps spot attack spikes
```spl
index=main sourcetype="WinEventLog:Security"
| timechart count by EventCode limit=5
```

## 6. Top Event IDs
**Purpose:** Identifies most frequent event types — reveals dominant activity patterns
```spl
index=main sourcetype="WinEventLog:Security"
| stats count by EventCode
| sort -count
| head 10
```

## 7. Login Success vs Failure
**Purpose:** Compares successful vs failed logins — high failure ratio = attack indicator
```spl
index=main sourcetype="WinEventLog:Security"
(EventCode=4624 OR EventCode=4625)
| eval Status=if(EventCode=4624,"Success","Failed")
| stats count by Status
```

## 8. Live Event Feed
**Purpose:** Real-time stream of latest security events for live monitoring
```spl
index=main sourcetype="WinEventLog:Security"
| table _time, EventCode, user, host
| sort -_time
| head 50
```