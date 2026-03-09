# Security-log-analysis
Security Log Analysis Investigation

This project demonstrates analysis of simulated network log data.

The dataset contains authentication and connection events including:
- timestamps
- user IDs
- source and destination IP addresses
- connection status (blocked / allowed)

Investigation tasks included:
- identifying repeated blocked access attempts
- examining external IP traffic patterns
- analysing login activity by hour

Findings:
- Multiple blocked connections occur between 02:10–03:15, originating from external IP ranges such as 203.0.113.45
- This pattern may indicate automated scanning or probing activity targeting services such as SSH, FTP, and SMTP
- Ports targeted include:
- 22 (SSH)
- 21 (FTP)
- 23 (Telnet)
- 25 (SMTP)
- 3389 (RDP)
- From 09:00 onwards, connections originate from internal addresses 10.x.x.x and are not blocked, suggesting legitimate user activity during business hours
