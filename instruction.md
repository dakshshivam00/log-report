Parse the Apache-style access log at /app/access.log and write a JSON summary to /app/report.json.

Each non-empty line is one request. The client IP is the first whitespace-separated field. The request path is the token immediately after the HTTP method inside the quoted request (for example, GET /index.html HTTP/1.1 yields path /index.html).

/app/report.json must be a JSON object with exactly these keys:
- total_requests: integer count of non-empty log lines
- unique_ips: integer count of distinct client IPs
- top_path: the request path that appears most frequently (ties may be broken by choosing any of the tied paths; for this log there is a unique winner)

Success criteria:
1. /app/report.json exists and is valid JSON containing exactly the keys total_requests, unique_ips, and top_path.
2. total_requests equals the number of non-empty lines in /app/access.log.
3. unique_ips equals the number of distinct client IP addresses in the log.
4. top_path equals the most frequent request path in the log.
