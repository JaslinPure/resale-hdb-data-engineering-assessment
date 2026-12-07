# Part 2 assumptions

This file lists every assumption behind the Part 2 architecture diagram.

Each assumption has an ID, for example **A2**. The same ID shows as an amber tag on the diagram, next to the part that depends on it. The plain numbers 1 to 5 on the diagram are different: they are the steps of the data flow.

Each entry gives the assumption, the reason for it, what changes if it is wrong, and where it shows on the diagram.

## Summary

| ID | Assumption |
| --- | --- |
| [A1](#a1-one-aws-region-singapore) | One AWS Region: Singapore |
| [A2](#a2-one-availability-zone-for-the-nat-gateway-and-the-firewall) | One Availability Zone for the NAT gateway and the firewall |
| [A3](#a3-a-monthly-batch-run-is-enough) | A monthly batch run is enough |
| [A4](#a4-the-datagovsg-host-names-do-not-change) | The data.gov.sg host names do not change |
| [A5](#a5-hdb-has-a-production-api-key-so-5-copy-tasks-run-at-the-same-time) | HDB has a production API key, so 5 copy tasks run at the same time |
| [A6](#a6-files-from-outside-hdb-are-not-trusted-until-scanned) | Files from outside HDB are not trusted until scanned |
| [A7](#a7-each-file-is-under-the-100-gb-malware-scan-limit) | Each file is under the 100 GB malware scan limit |
| [A8](#a8-the-data-is-small-so-a-glue-python-shell-job-runs-the-part-1-code) | The data is small, so a Glue Python shell job runs the Part 1 code |
| [A9](#a9-vpc-1-and-vpc-2-are-in-one-aws-account) | VPC 1 and VPC 2 are in one AWS account |
| [A10](#a10-sizes-and-retention-periods-are-example-values) | Sizes and retention periods are example values |
| [A11](#a11-the-hash-key-is-a-secret-in-secrets-manager) | The hash key is a secret in Secrets Manager |
| [A12](#a12-users-reach-tableau-over-vpn-or-direct-connect) | Users reach Tableau over VPN or Direct Connect |

## Ingestion and processing

### A1. One AWS Region: Singapore

- **Assumption:** All HDB resources run in the AWS Region ap-southeast-1 (Singapore).
- **Why:** HDB is a Singapore agency, and data residency in Singapore is the likely rule. When the download stays in one Region, it is faster and costs less.
- **If this is wrong:** If HDB needs a second Region for disaster recovery, add S3 replication of the raw bucket and deploy the same infrastructure code in the second Region.
- **Shown on:** the Region label.

### A2. One Availability Zone for the NAT gateway and the firewall

- **Assumption:** In VPC 1, the NAT gateway and the Network Firewall endpoint run in one Availability Zone.
- **Why:** The run is a monthly batch. If that zone fails, the run waits and runs again later. A second zone doubles the fixed cost of the NAT gateway and the firewall.
- **If this is wrong:** If the run has a tight deadline, put a NAT gateway and a firewall endpoint in each zone, with one route table per zone.
- **Shown on:** the Availability Zone box in VPC 1.

### A3. A monthly batch run is enough

- **Assumption:** The data scientists need fresh data once a month. One scheduled run per month is enough.
- **Why:** The assignment asks for batch ingestion. Resale prices are analysed by month, so the data does not need to be fresher than that.
- **If this is wrong:** Change the EventBridge Scheduler expression, for example to daily. Nothing else changes.
- **Shown on:** EventBridge Scheduler.

### A4. The data.gov.sg host names do not change

- **Assumption:** The firewall allows HTTPS to two host names only: `api-open.data.gov.sg` (downloads) and `api-production.data.gov.sg` (the file list). It checks the name in each request (the TLS SNI), and drops and logs all other traffic. data.gov.sg keeps these two names.
- **Why:** The IP addresses behind these names change, so a security group cannot filter them. A host name rule can.
- **If this is wrong:** If data.gov.sg adds a new host, the firewall drops the call and the run fails with a logged drop. Add the new name to the firewall rule.
- **Shown on:** the Network Firewall.

### A5. HDB has a production API key, so 5 copy tasks run at the same time

- **Assumption:** HDB uses a data.gov.sg production API key. The Map state runs at most 5 copy tasks at the same time, one per file today. Each task polls for its download link every 10 seconds. After a "429 Too many requests" error, it waits longer before each new try, up to 3 tries.
- **Why:** data.gov.sg allows 10 download calls per 10 seconds with a production key. 5 tasks stay well inside that limit. The file downloads from the data.gov.sg S3 bucket do not count toward it.
- **If this is wrong:** With a development key, the limit is 4 calls per 10 seconds. Run 2 copy tasks at the same time.
- **Shown on:** the copy tasks.

### A6. Files from outside HDB are not trusted until scanned

- **Assumption:** HDB does not trust a file from outside until it is scanned for malware. Each file goes to a landing bucket first. Only clean files move to raw.
- **Why:** The files come from the internet. Nothing in the data lake should come straight from outside.
- **If this is wrong:** Remove the landing bucket and the scan, and write each file straight to raw. This saves one bucket and one step.
- **Shown on:** GuardDuty.

### A7. Each file is under the 100 GB malware scan limit

- **Assumption:** Each file is smaller than 100 GB. That is the largest file GuardDuty Malware Protection for S3 can scan, and AWS does not raise it.
- **Why:** The largest file today is 29 MB. The step that moves a clean file from landing to raw does a multipart copy, so it has no size limit of its own.
- **If this is wrong:** GuardDuty returns "size limit exceeded" for a larger file. The workflow treats that result like a threat. The file stays in landing, and SNS sends an alert.
- **Shown on:** the landing bucket.

### A8. The data is small, so a Glue Python shell job runs the Part 1 code

- **Assumption:** Today the collection has 5 files and 84 MB in total, about 113,000 rows in scope. A Glue Python shell job runs the Part 1 pipeline code with pandas, on one worker. The job writes the output sets as Parquet files. It runs inside VPC 2 through a Glue network connection, so it gets a network interface and a security group.
- **Why:** Part 2 operationalises the Part 1 pipeline. Running the same code keeps one set of rules, tested once. One worker processes this data in seconds.
- **If this is wrong:** If the data grows much larger, switch the job to Glue Spark.
- **Shown on:** the Glue job in VPC 2.

### A9. VPC 1 and VPC 2 are in one AWS account

- **Assumption:** VPC 1 and VPC 2 are in the same HDB AWS account.
- **Why:** One account keeps the design simple for this assignment.
- **If this is wrong:** Best practice puts the ingestion zone (VPC 1 and the landing bucket) in its own account. The design works the same way, with bucket policies that permit the other account's roles.
- **Shown on:** the AWS Cloud label.

### A10. Sizes and retention periods are example values

- **Assumption:** These numbers are examples, to adjust after the first runs:
  - a copy task gets 1 vCPU and 2 GB of memory
  - each part of the upload is 16 MB
  - the landing bucket deletes a file after 7 days
  - ECR keeps the last 10 images
- **Why:** A copy task streams the file, so it needs little memory. 7 days gives time to look into a failed run.
- **If this is wrong:** Change the value in the infrastructure code. No design change.
- **Shown on:** the large files note.

### A11. The hash key is a secret in Secrets Manager

- **Assumption:** The Glue job hashes the resale identifier with HMAC-SHA256. The key is a secret in Secrets Manager, and only the Glue job role can read it. The Part 1 notebook reads the same kind of key from an environment variable.
- **Why:** A keyed hash stops a dictionary attack. Without the key, nobody can rebuild the hash from a guessed identifier. The identifier has only about 2 billion possible values, so a plain hash of every value takes minutes.
- **If this is wrong:** If HDB rotates the key, every hashed value changes. The hashed set must then be rebuilt from the transformed set.
- **Shown on:** Secrets Manager.

## Tableau

### A12. Users reach Tableau over VPN or Direct Connect

- **Assumption:** The data scientists reach Tableau Server from the HDB office network, over a VPN or Direct Connect. They do not come in over the internet.
- **Why:** VPC 3 has no internet gateway, so this is the only way in.
- **If this is wrong:** If users must reach Tableau from outside the office, add an internal load balancer with single sign-on, behind the existing HDB remote access.
- **Shown on:** the VPN or Direct Connect icon.
