Analyze the Apache-style access log located in the working directory.

Requirements:

1. Parse all entries in access.log.
2. Generate a JSON report.
3. Save the report to:

   /app/report.json

4. The JSON report must contain:

   - total_requests
   - unique_ips
   - top_path

5. total_requests must equal the total number of log entries.
6. unique_ips must equal the number of distinct client IP addresses.
7. top_path must equal the most frequently requested URL path.

Success Criteria:

1. /app/report.json exists.
2. The file contains valid JSON.
3. All required fields are present.
4. The values accurately reflect the contents of access.log.