# Performancetesting-using--Jmeter

Performance testing  practical implementations using Apache JMeter.

1.Project Overview
This project focuses on performance testing of the NOMISS Admin Panel Users API using Apache JMeter.
The objective is to evaluate how the Users API responds to multiple requests and analyse response times, throughput and error rates.

2.Application

Application: NOMISS
Module: Admin Panel – Users
Testing Tool: Apache JMeter
Environment: Staging
API Method: GET

3.API Under Test
GET /v1/admin/users?page=1&limit=20

4.Test Activities

JMeter test plan configuration
HTTP Request and Header Manager setup
Authentication and response validation
Baseline testing
100-user load testing
Response-time and error analysis
HTML Dashboard reporting

5.Project Structure

Test-Plan: JMeter test plans
Test-Data: Test input data
Results: Test execution results
Reports: HTML performance reports
Documentation: Test scenarios and execution notes
Recording: Recorded requests, if applicable

6.Prerequisites
Apache JMeter 5.6.3
Java installed and configured
Access to the NOMISS Staging environment
Valid access token configured in the JMeter test plan
Check JMeter installation:
jmeter -v

7.GUI Mode Execution
GUI mode allows users to configure, execute, and analyse the test plan through the JMeter interface.
Step 1: Open JMeter
jmeter

Step 2: Open the test plan
Go to File → Open.
Select Admin-Panel-Performance-Testing/Testplan/NOMISS_Admin_userspage.jmx.

Step 3: Configure the Thread Group
Update the following parameters as required:
Number of Threads (Users)
Ramp-Up Period (seconds)
Loop Count

Step 4: Execute the test
Click the Start button (green play icon).

Note:Authentication Configuration
The JMeter test plan uses an access token to authenticate requests to the NOMISS Admin Users API.
- The ACCESS_TOKEN variable is maintained in the JMeter Test Plan under User Defined Variables.
- The actual access token is intentionally not stored in the GitHub repository for security reasons.
- Before execution, provide a valid access token in the ACCESS_TOKEN variable.
- The access token expires after 900 seconds (15 minutes). Generate a fresh token when required.
- Ensure that actual access tokens and other credentials are never committed to GitHub.

Step 5: View the results
Use the configured listeners, such as Summary Report and View Results Tree, to analyse the execution.

8.Non-GUI Mode Execution
Non-GUI mode is recommended for performance testing because it reduces resource consumption compared to GUI execution.

Run the following commands from the project root directory.
Step 1: Execute the JMeter test plan
jmeter -n -t "Admin-Panel-Performance-Testing/Testplan/NOMISS_Admin_userspage.jmx" -l "Admin-Panel-Performance-Testing/Results/NOMISS_Users_5Users.jtl"

Command explanation:

-n – Runs JMeter in Non-GUI mode.
-t – Specifies the JMeter test plan.
-l – Specifies the output JTL results file.
Use a different JTL filename for each execution to preserve previous results.

9.HTML Dashboard Report Generation
After completing the Non-GUI execution, generate the HTML Dashboard using the JTL results file.

Step 1: Generate the HTML Dashboard
jmeter -g "Admin-Panel-Performance-Testing/Results/NOMISS_Users_5Users.jtl" -o "Admin-Panel-Performance-Testing/Reports/5Users"

Command explanation:

-g – Generates an HTML Dashboard from an existing JTL file.
-o – Specifies the output directory for the HTML report.

Note: The output directory must be empty or must not already exist.

Step 2: Open the HTML Dashboard in Chrome
open -a "/Applications/Google Chrome .app" "Admin-Panel-Performance-Testing/Reports/5Users/index.html"
Alternatively, open index.html through Finder using your preferred browser.

10.Understanding JMeter Reports

JTL File (.jtl)

Contains individual request execution results.
Includes response time, response code, latency, success/failure status, and other sample details.
Acts as the source file for generating the HTML Dashboard.

HTML Dashboard Report:-

The dashboard provides the following performance metrics and visualisations:
Statistics – Samples, Average, Min, Max, Error %, Throughput.
Response Times Over Time.
Response Time Percentiles.
Active Threads Over Time.
Hits Per Second.
Response Codes.
Errors and other performance metrics.

11.Summary Report

The Summary Report listener in JMeter displays aggregated performance metrics:

Samples
Average
Min
Max
Std. Dev.
Error %
Throughput
Received KB/sec
Sent KB/sec
Avg. Bytes
The Summary Report can be saved separately as a CSV file from the JMeter GUI.

12.Important Notes

Update the access token before execution if the existing token has expired.
Keep access tokens confidential. Do not commit actual tokens to GitHub.
Use unique JTL filenames for different test executions.
Generate the HTML Dashboard from the corresponding JTL file.
Use a new or empty output directory when generating an HTML Dashboard.
