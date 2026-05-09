# Log Analytics Interview Questions

---

## Beginner Questions

1. What is Azure Log Analytics and what is its primary purpose?
2. What is a Log Analytics workspace and what does it store?
3. What is the Kusto Query Language (KQL) and how is it used in Log Analytics?
4. What is the difference between Log Analytics and Azure Monitor?
5. What are the data sources that can send data to a Log Analytics workspace?
6. What is a table in Log Analytics and how is data organized?
7. What is the default data retention period for a Log Analytics workspace?
8. What is the difference between interactive retention and total retention in Log Analytics?
9. What is a saved query in Log Analytics?
10. What is the difference between a workspace-based and a classic Application Insights resource?
11. What is the Log Analytics agent and what has replaced it?
12. What is a Data Collection Rule (DCR) and how does it relate to Log Analytics?
13. What is the difference between the `search` and `where` operators in KQL?
14. What is the `summarize` operator in KQL used for?
15. What is the `join` operator in KQL and when would you use it?
16. What is the difference between `project` and `extend` in KQL?
17. What is the `render` operator in KQL?
18. What is the Log Analytics workspace pricing model?
19. What is the difference between Pay-As-You-Go and commitment tier pricing in Log Analytics?
20. What is a Log Analytics workspace linked service?

---

## Intermediate Questions

1. How do you configure data collection from Azure resources using diagnostic settings?
2. How do you configure the Log Analytics agent to collect custom logs?
3. What is the difference between the MMA agent and the Azure Monitor Agent for Log Analytics?
4. How do you configure Log Analytics to collect Windows Event Logs?
5. How do you configure Log Analytics to collect Linux syslog?
6. How do you configure Log Analytics to collect IIS logs?
7. What is the Heartbeat table in Log Analytics and how is it used?
8. How do you configure cross-workspace queries in Log Analytics?
9. What is the difference between workspace-level RBAC and table-level RBAC in Log Analytics?
10. How do you configure data export from Log Analytics to Azure Storage or Event Hub?
11. What is the Log Analytics workspace purge feature and when would you use it?
12. How do you configure Log Analytics for AKS Container Insights?
13. What is the difference between ContainerLog and ContainerLogV2 tables in Log Analytics?
14. How do you configure custom tables in Log Analytics?
15. What is the Log Analytics ingestion API and how is it used?
16. How do you configure Log Analytics workspace replication?
17. What is the difference between dedicated clusters and standard workspaces in Log Analytics?
18. How do you configure Log Analytics for Microsoft Sentinel integration?
19. What is the Log Analytics workspace transformation feature?
20. How do you configure Log Analytics to collect Azure Activity Logs?

---

## Advanced Questions

1. How does Log Analytics implement data ingestion and what are the latency characteristics?
2. What is the Log Analytics dedicated cluster and when should you use it?
3. How does Log Analytics implement data partitioning and indexing?
4. What are the Log Analytics workspace limits and how do you design around them?
5. How does Log Analytics implement customer-managed keys (CMK)?
6. What is the Log Analytics workspace data export feature and how does it work?
7. How does Log Analytics implement cross-resource queries?
8. What is the difference between Log Analytics and Azure Data Explorer for log analysis?
9. How does Log Analytics implement data transformation at ingestion time?
10. What is the Log Analytics workspace capacity reservation and how does it work?
11. How does Log Analytics handle data sovereignty and compliance requirements?
12. What is the Log Analytics Private Link Scope and how does it work?
13. How does Log Analytics implement table-level data retention?
14. What is the Log Analytics workspace summary rules feature?
15. How does Log Analytics implement auxiliary logs for cost optimization?

---

## Scenario-Based Questions

1. Your organization needs to centralize logs from 100 Azure subscriptions into a single Log Analytics workspace. How do you design this architecture?
2. A security team needs to query logs from the last 2 years but the workspace retention is set to 90 days. How do you provide access to historical data?
3. You need to implement a KQL query to detect failed login attempts across all VMs in the last 24 hours. How do you write this query?
4. Your Log Analytics workspace is ingesting 500 GB/day and costs are exceeding budget. How do you optimize?
5. You need to implement real-time alerting on specific log patterns with sub-minute latency. How do you configure this?
6. A compliance requirement mandates that log data cannot leave a specific Azure region. How do you configure Log Analytics for this?
7. You need to implement a Log Analytics solution that correlates AKS pod logs with application traces. How do you design this?
8. Your team needs to implement custom log parsing for a proprietary application log format. How do you configure this in Log Analytics?
9. You need to implement a chargeback model where each team is billed for their Log Analytics usage. How do you implement this?
10. A security incident requires forensic analysis of logs from 6 months ago. How do you access and query this data?

---

## Troubleshooting Questions

1. Log Analytics is not receiving data from a VM despite the agent being installed. How do you diagnose?
2. KQL queries are timing out for large datasets. How do you optimize query performance?
3. Log Analytics data ingestion latency is higher than expected. How do you investigate?
4. Custom log collection is not working as expected. How do you troubleshoot?
5. Log Analytics workspace is approaching its daily cap. How do you diagnose what is consuming the most data?
6. Cross-workspace queries are failing with permission errors. How do you troubleshoot?
7. Log Analytics data export to Event Hub is failing. How do you diagnose?
8. Container Insights logs are missing for some AKS pods. How do you troubleshoot?
9. Log Analytics workspace transformation rules are not applying correctly. How do you debug?
10. Log Analytics Private Link is blocking data ingestion from specific sources. How do you diagnose?

---

## Production Incident Questions

1. Log Analytics workspace hits the daily ingestion cap, causing all monitoring data to stop flowing. How do you respond?
2. A misconfigured data collection rule causes sensitive data to be ingested into Log Analytics. How do you respond?
3. Log Analytics workspace is accidentally deleted, losing all monitoring data. How do you recover?
4. Log Analytics ingestion latency spikes to 30+ minutes during a critical incident, delaying detection. How do you respond?
5. A Log Analytics workspace CMK key rotation causes data ingestion to fail. How do you recover?
6. Log Analytics Private Link configuration change causes all agents to stop sending data. How do you recover?
7. A KQL query in a critical alert rule causes workspace performance degradation. How do you respond?
8. Log Analytics data export to a storage account fails, causing compliance data gaps. How do you respond?
9. A workspace transformation rule accidentally drops critical security logs. How do you recover?
10. Log Analytics workspace RBAC change accidentally grants unauthorized access to sensitive logs. How do you respond?

---

## Architecture Design Questions

1. How do you design a Log Analytics workspace architecture for a large enterprise?
2. How do you architect Log Analytics for a multi-region deployment with data sovereignty requirements?
3. How do you design the Log Analytics data collection strategy for AKS at scale?
4. How do you architect Log Analytics for a security operations center (SOC)?
5. How do you design the Log Analytics cost optimization strategy for a large organization?
6. How do you architect Log Analytics for compliance with GDPR requirements?
7. How do you design the Log Analytics workspace hierarchy for a multi-tenant platform?
8. How do you architect Log Analytics for disaster recovery?
9. How do you design the Log Analytics integration with SIEM solutions?
10. How do you architect Log Analytics for a DevOps platform with multiple teams?

---

## Security Questions

1. How do you implement table-level RBAC in Log Analytics?
2. How do you configure Log Analytics with customer-managed keys?
3. How do you implement data masking for sensitive information in Log Analytics?
4. How do you audit Log Analytics workspace access and queries?
5. How do you configure Log Analytics Private Link for network isolation?
6. How do you implement Log Analytics workspace lockdown to prevent data deletion?
7. How do you detect and alert on suspicious query patterns in Log Analytics?
8. How do you implement compliance data retention policies in Log Analytics?
9. How do you secure Log Analytics data export?
10. How do you implement separation of duties for Log Analytics administration?

---

## Cost Optimization Questions

1. What are the cost components of a Log Analytics workspace?
2. How do you identify and reduce high-volume, low-value data sources in Log Analytics?
3. What is the cost benefit of using commitment tiers vs Pay-As-You-Go in Log Analytics?
4. How do you implement data filtering at the collection point to reduce ingestion costs?
5. How do you use Log Analytics workspace transformation to reduce data volume?
6. What is the cost impact of enabling Container Insights for AKS?
7. How do you optimize Log Analytics costs using auxiliary logs for verbose data?
8. How do you implement a daily cap in Log Analytics and what are the risks?
9. How do you use Azure Cost Management to track Log Analytics spending?
10. How do you right-size Log Analytics data retention based on actual query patterns?

---

## Hands-On Practical Questions

1. Write a KQL query to find the top 10 VMs by CPU utilization in the last hour.
2. Write a KQL query to detect failed SSH login attempts in the last 24 hours.
3. Write a KQL query to calculate the error rate for an application over the last 7 days.
4. How do you create a custom table in Log Analytics using the ingestion API?
5. Write a KQL query to join AKS pod logs with container metrics.
6. How do you configure a Log Analytics workspace daily cap using Azure CLI?
7. Write a KQL query to calculate p95 and p99 latency for an API endpoint.
8. How do you export Log Analytics query results to a CSV file?
9. Write a KQL query to detect anomalous network traffic patterns.
10. How do you configure Log Analytics data export to Azure Storage using Azure CLI?

---

## CI/CD Questions

1. How do you manage Log Analytics workspace configuration as code using Terraform?
2. How do you deploy saved KQL queries as code in a CI/CD pipeline?
3. How do you implement Log Analytics workspace configuration validation in a CI/CD pipeline?
4. How do you automate Log Analytics data collection rule deployment?
5. How do you implement Log Analytics workspace drift detection?
6. How do you manage Log Analytics workspace RBAC as code?
7. How do you implement automated KQL query testing in a CI/CD pipeline?
8. How do you deploy Log Analytics workspace transformation rules using CI/CD?
9. How do you manage Log Analytics workspace retention policies as code?
10. How do you implement Log Analytics configuration promotion across environments?

---

## Monitoring & Observability Questions

1. How do you implement the USE method (Utilization, Saturation, Errors) using Log Analytics?
2. How do you configure Log Analytics for distributed tracing correlation?
3. How do you implement SLO tracking using Log Analytics queries?
4. How do you configure Log Analytics for AIOps and anomaly detection?
5. How do you implement log-based alerting with complex KQL conditions?
6. How do you configure Log Analytics for security information and event management (SIEM)?
7. How do you implement business intelligence dashboards using Log Analytics data?
8. How do you configure Log Analytics for infrastructure dependency mapping?
9. How do you implement capacity planning using Log Analytics historical data?
10. How do you configure Log Analytics for compliance reporting?

---

## Terraform/IaC Questions

1. How do you provision a Log Analytics workspace with retention settings using Terraform?
2. How do you manage Log Analytics workspace solutions using Terraform?
3. How do you configure Log Analytics data collection rules using Terraform?
4. How do you manage Log Analytics workspace RBAC using Terraform?
5. How do you configure Log Analytics Private Link using Terraform?
