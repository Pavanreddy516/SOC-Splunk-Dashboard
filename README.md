# SOC Monitoring Dashboard | Splunk SIEM

## Overview
Developed a real-time SOC (Security Operations Center) dashboard using Splunk Enterprise to monitor and analyze Windows Security event logs.  
The dashboard helps detect suspicious activities such as failed logins, privilege escalation, and unusual process execution.

---

## Key Features
- Real-time monitoring of Windows security events  
- Detection of authentication anomalies and suspicious activities  
- Visualization of security trends using an 8-panel dashboard  
- Live event tracking for faster incident response  

---

## Dashboard Panels
- Total Security Events  
- Successful Logins (Event ID 4624)  
- Failed Logins (Event ID 4625)  
- Privilege Assignments (Event ID 4672)  
- Security Events Over Time  
- Top Event IDs  
- Login Success vs Failure  
- Live Event Feed  

---

## Tech Stack
- Splunk Enterprise  
- Splunk Universal Forwarder  
- Windows Event Logs  
- SPL (Search Processing Language)  

---

## Event IDs Monitored

| Event ID | Description | Observations |
|----------|------------|--------------|
| 4624 | Successful Logon | High frequency events indicating normal user activity |
| 4625 | Failed Logon | Used to detect brute-force or unauthorized login attempts |
| 4672 | Privilege Assigned | Indicates admin or elevated privilege access |
| 4688 | Process Created | Helps identify suspicious process execution |
| 4798 | User Enumeration | Detects account discovery attempts |

---

## Sample Insights from Dashboard
- Monitored 100,000+ Windows security events  
- Identified repeated failed login attempts (Event ID 4625)  
- Observed privilege escalation patterns using Event ID 4672  
- Detected process creation activities using Event ID 4688  

---

## Setup Instructions
1. Install Splunk Enterprise  
2. Configure Splunk Universal Forwarder on Windows system  
3. Import the dashboard configuration file (`soc_dashboard.xml`)  
4. Ingest Windows Security logs into Splunk  
5. Execute SPL queries to visualize events  

---

## Project Structure

---

## Screenshots

![Dashboard Overview] (screenshots/dashboard_overview.png)

![Events Over Time] (screenshots/events_over_time.png)

![Live Event Feed] (screenshots/live_event_feed.png)

## Conclusion
(...)
