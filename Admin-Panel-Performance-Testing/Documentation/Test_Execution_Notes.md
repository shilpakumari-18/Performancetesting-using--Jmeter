Test Executions

"Two executions were performed"

Run 1 – 100-Request Authentication Failure

Configuration:

Number of Threads: 100
Ramp-up Period: 100 seconds
Loop Count: 1
Total Requests: 100

Results:

Metric                 Result
Total Requests          100
HTTP 401                100
Successful Requests      0
Failed Requests         100
Error Rate              100%

Observation:

All 100 requests returned HTTP 401 Unauthorized because the access token used during this execution had expired or was invalid.

This execution was not considered a valid performance result because the requests were rejected during authentication.

Run 2 – 100-Request Test with Refreshed Token

Configuration:

Number of Threads: 100
Ramp-up Period: 100 seconds
Loop Count: 1
Total Requests: 100

Results:

Metric                Result

Total Requests         100
HTTP 200               99
HTTP 502                1
Successful Requests    99
Failed Requests         1
Success Rate           99%
Error Rate              1%
Average Response Time  135 ms
Minimum Response Time  113 ms
Maximum Response Time  203 ms
Standard Deviation     19.47 ms
Throughput             1.01 requests/sec

Observation:

99 requests completed successfully with HTTP 200 OK.
One request returned HTTP 502 Bad Gateway.
The failed request took 124 ms.
The root cause of the 502 error has not yet been confirmed.
Backend application and gateway logs need to be checked.

Run 3 – 5-Request Successful Execution

Configuration:

Number of Threads: 5
Total Requests: 5
Execution Mode: Non-GUI
Loop Count: 1

Results:

Metric                Result

Total Requests         5
HTTP 200               5
Successful Requests    5
Failed Requests        0
Success Rate           100%
Error Rate              0%
Average Response Time  207 ms
Minimum Response Time  136 ms
Maximum Response Time  453 ms
Throughput             0.6 requests/sec

Observation:

All 5 requests completed successfully with HTTP 200 OK.
No failed requests were recorded.
The average response time was 207 ms.
The first request took 453 ms, while the remaining four requests took between 136 ms and 153 ms.
The HTML Dashboard was generated successfully from the JTL results file.


Run 3 - 100-Request Successful Execution

Execution Details

Test Type: Load Testing
Execution Mode: Non-GUI
Number of Virtual Users: 100
Ramp-up Period: 100 seconds
Loop Count: 1
Total Requests: 100
API: GET /v1/admin/users?page=1&limit=20

Results:

Metric                Result

Total Requests         100          
Successful Requests    100
Failed Requests        0
Success Rate           100%
Error Rate              0%
Average Response Time  123.84 ms
Minimum Response Time  100 ms
Maximum Response Time  492 ms
Throughput             1.01 requests/sec
Median                 116 ms
P90                    135.90 ms
P95                    154.50 ms
P99                    489.02 ms


Observations

All 100 requests received successful HTTP 200 responses.
No request failures were observed during this execution.
Most requests completed within approximately 100–150 ms.
The first request took 492 ms, which was the highest response time.
A few requests showed temporary response-time increases.
P90 and P95 indicate that the majority of requests completed within a relatively short response time.
P99 was higher because of the slower request in the execution.

Conclusion

The API handled the tested workload of 100 virtual users with a 100-second ramp-up period without any failed requests. Response times were consistent for most requests, although a few slower responses were observed.