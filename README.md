# Web Server Log Analysis using Splunk

## Objective
Analyze web access logs in Splunk to find top visitors and detect
scanning behavior (many HTTP 404 errors from one IP).

## Tools
Splunk Enterprise, SPL

## Dataset
web_logs_clean.csv - a small sample web log file I created for
practice (16 events).

## Steps
1. Uploaded web_logs_clean.csv into Splunk
2. Found top client IPs and HTTP status codes
3. Counted 404 errors per IP
4. Created detection rule: 404 count > 5 per IP
5. Built a 4-panel dashboard and a scheduled alert
6. Investigated the suspicious IP and wrote an incident report

## Findings
IP 203.0.113.50 made 7 requests for non-existent pages
(/admin, /.env, /backup.zip, etc.) in 7 seconds. This looks like
automated scanning. No sensitive page was reached.

## Recommended Actions
Monitor or block the IP, add rate limiting, use a WAF, and make
sure admin and backup files are not exposed.

## Files
- web_logs_clean.csv - dataset
- queries.txt - all SPL queries
- Incident_Report.pdf - incident report
- screenshots/ - results, dashboard, alert

## Note
This project uses sample data created for learning purposes.
