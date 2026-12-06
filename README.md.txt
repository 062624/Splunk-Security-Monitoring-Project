# Security Monitoring & Log Analysis Environment – Splunk SIEM

## Project Overview
Completed a hands-on security monitoring and log analysis project. Used Splunk SIEM to investigate Windows Server and Apache Web Server logs, identify unusual activity, analyze security events, and evaluate alert configurations.

## Objectives
- Monitor and analyze Windows Server security logs.
- Investigate Apache Web Server access logs.
- Identify unusual authentication activity and web traffic patterns.
- Analyze dashboards, event signatures, and security alerts.
- Evaluate detection thresholds and recommend improvements.

## Tools & Technologies
- Splunk Enterprise (SIEM)
- Windows Server Logs
- Apache Web Server Logs
- Windows Event Analysis
- HTTP Methods and Response Codes
- Security Dashboards and Alerting

## Investigation 1: Windows Server Log Analysis

**Activities performed:**
- Compared severity counts and failed activity reports.
- Reviewed successful and failed login activity.
- Analyzed account lockout and password reset event signatures.
- Identified unusual activity involving User A and User K.
- Examined event frequency and peak activity periods.
- Evaluated alert thresholds for failed authentication and successful logins.

**Key Findings:**
- High-severity event counts increased from 329 to 1,316 across the reviewed reports.
- Failed activity counts increased from 142 to 279.
- Account lockout and password reset signatures showed notable activity.
- User A and User K showed elevated activity during different time periods.

## Investigation 2: Apache Web Server Log Analysis

**Activities performed:**
- Analyzed HTTP methods, referrer domains, and response codes.
- Investigated unusual HTTP POST request patterns.
- Reviewed geographic activity using Splunk cluster maps.
- Examined frequently accessed URIs.
- Evaluated alerts for international activity and HTTP POST requests.

**Key Findings:**
- HTTP POST activity peaked at 2,592 requests between 7 PM and 9 PM.
- Washington, D.C. showed a notable activity count of 1,336.
- The VSI Account Logon.php URI received the highest volume of requests.
- Reviewed potential brute-force, credential-stuffing, and denial-of-service scenarios.

## Skills Demonstrated
- SIEM Monitoring and Log Analysis
- Windows Security Event Investigation
- Web Server Log Analysis
- Authentication Monitoring
- HTTP Traffic Analysis
- Anomaly Identification
- Alert Evaluation and Threshold Tuning
- Security Reporting and Documentation

## Project Outcome
Developed practical experience analyzing security logs, recognizing unusual activity patterns, evaluating alert effectiveness, and documenting investigation findings. Gained experience using SIEM dashboards to support security monitoring and threat investigation.

**Project Type:**Hands-on Security Monitoring Lab