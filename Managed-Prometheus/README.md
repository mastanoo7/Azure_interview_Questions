# Azure Managed Prometheus Interview Questions

---

## Beginner Questions

1. What is Azure Managed Prometheus and how does it differ from self-hosted Prometheus?
2. What is an Azure Monitor workspace and how does it relate to Managed Prometheus?
3. What is the Prometheus data model and how are metrics structured?
4. What is a Prometheus metric type and what are the four types?
5. What is PromQL and what is it used for?
6. What is a Prometheus scrape target and how is it configured?
7. What is a Prometheus recording rule and why is it used?
8. What is a Prometheus alerting rule and how does it differ from a recording rule?
9. What is the difference between Prometheus pull and push models?
10. What is the Prometheus remote write protocol?
11. How does Azure Managed Prometheus integrate with AKS?
12. What is the Prometheus Operator and how does it simplify Prometheus configuration?
13. What is a ServiceMonitor in the Prometheus Operator?
14. What is a PodMonitor in the Prometheus Operator?
15. What is the difference between Prometheus and Azure Monitor metrics?
16. What is the Prometheus pushgateway and when would you use it?
17. What is the Prometheus node exporter and what metrics does it collect?
18. What is the kube-state-metrics exporter and what does it expose?
19. What is the difference between instant vectors and range vectors in PromQL?
20. What is the Prometheus `rate()` function and when do you use it?

---

## Intermediate Questions

1. How does Azure Managed Prometheus implement data ingestion from AKS?
2. What is the Azure Monitor metrics scraper and how does it work?
3. How do you configure custom scrape targets in Azure Managed Prometheus?
4. How do you configure Prometheus recording rules in Azure Managed Prometheus?
5. How do you configure Prometheus alerting rules in Azure Managed Prometheus?
6. What is the difference between Azure Managed Prometheus and Container Insights for AKS monitoring?
7. How do you configure Azure Managed Prometheus to scrape custom application metrics?
8. What is the Prometheus remote write endpoint for Azure Managed Prometheus?
9. How do you configure Prometheus Operator CRDs with Azure Managed Prometheus?
10. How do you configure Azure Managed Prometheus with Azure Managed Grafana?
11. What is the difference between default and custom scrape configurations in Azure Managed Prometheus?
12. How do you configure metric relabeling in Azure Managed Prometheus?
13. What is the Azure Monitor workspace data retention for Prometheus metrics?
14. How do you configure Azure Managed Prometheus for multi-cluster monitoring?
15. What is the difference between node-level and pod-level metrics in Azure Managed Prometheus?
16. How do you configure Prometheus alert manager integration with Azure Managed Prometheus?
17. What is the Prometheus `histogram_quantile()` function and how is it used?
18. How do you configure Prometheus to scrape metrics from Azure services?
19. What is the difference between `increase()` and `rate()` in PromQL?
20. How do you configure Prometheus metric cardinality limits?

---

## Advanced Questions

1. How does Azure Managed Prometheus implement high availability and data durability?
2. What are the Azure Managed Prometheus service limits and how do you design around them?
3. How does Azure Managed Prometheus implement data ingestion at scale?
4. What is the difference between Azure Managed Prometheus and Thanos for long-term metric storage?
5. How does Azure Managed Prometheus handle metric cardinality explosion?
6. What is the Prometheus TSDB (Time Series Database) and how does Azure Managed Prometheus implement it?
7. How does Azure Managed Prometheus implement query federation?
8. What is the impact of high cardinality metrics on Azure Managed Prometheus performance?
9. How does Azure Managed Prometheus implement data compaction and downsampling?
10. What is the difference between Azure Managed Prometheus and VictoriaMetrics?
11. How does Azure Managed Prometheus handle metric ingestion during AKS node failures?
12. What is the Prometheus exemplar feature and how is it used for trace correlation?
13. How does Azure Managed Prometheus implement RBAC for metric access?
14. What is the Prometheus native histograms feature and how does it improve accuracy?
15. How does Azure Managed Prometheus integrate with Azure Policy for compliance?

---

## Scenario-Based Questions

1. Your AKS cluster has 500 pods and you need to monitor custom application metrics alongside infrastructure metrics using Azure Managed Prometheus. How do you design the scrape configuration?
2. A PromQL query for p99 latency is returning incorrect results. How do you diagnose and fix the query?
3. Your Azure Managed Prometheus workspace is approaching the metric ingestion limit. How do you optimize?
4. You need to implement SLO-based alerting using Prometheus recording rules and alerting rules. How do you design this?
5. Your team needs to query Prometheus metrics from multiple AKS clusters in a single Grafana dashboard. How do you implement this?
6. A microservice is not appearing in Prometheus metrics despite having the correct annotations. How do you diagnose?
7. You need to implement Prometheus alerting that fires when error budget burn rate exceeds a threshold. How do you write the PromQL expression?
8. Your Prometheus metrics cardinality is causing performance issues. How do you identify and reduce high-cardinality metrics?
9. You need to implement Prometheus recording rules to pre-compute expensive queries for dashboard performance. How do you design this?
10. A compliance requirement mandates that Prometheus metrics must be retained for 13 months. How do you implement this with Azure Managed Prometheus?

---

## Troubleshooting Questions

1. Prometheus metrics are not being scraped from AKS pods despite correct annotations. How do you diagnose?
2. PromQL queries are returning unexpected results. How do you debug the query?
3. Azure Managed Prometheus is not receiving metrics from a custom scrape target. How do you troubleshoot?
4. Prometheus alerting rules are not firing despite the condition being met. How do you investigate?
5. Metric cardinality is causing Azure Managed Prometheus to reject ingestion. How do you diagnose and resolve?
6. Recording rules are not being evaluated correctly. How do you troubleshoot?
7. Azure Managed Prometheus remote write from a self-hosted Prometheus is failing. How do you diagnose?
8. Prometheus metrics show gaps during AKS node pool scaling events. How do you investigate?
9. Grafana dashboards show stale Prometheus data. How do you diagnose the issue?
10. Azure Managed Prometheus workspace query performance is degraded. How do you investigate?

---

## Production Incident Questions

1. Azure Managed Prometheus stops ingesting metrics during a regional outage. How do you respond?
2. A PromQL alerting rule generates a false positive storm during a deployment. How do you respond?
3. Prometheus metric cardinality explosion causes ingestion failures across the entire AKS fleet. How do you respond?
4. Azure Managed Prometheus workspace is accidentally deleted, losing all metric history. How do you respond?
5. A recording rule misconfiguration causes incorrect SLO calculations, triggering false alerts. How do you respond?
6. Azure Managed Prometheus remote write endpoint becomes unavailable, causing metric gaps. How do you respond?
7. Prometheus scrape configuration change causes all custom metrics to stop being collected. How do you recover?
8. Azure Monitor workspace RBAC change blocks Grafana from querying Prometheus metrics. How do you recover?
9. Prometheus alerting rules fire simultaneously for all services due to a shared dependency failure. How do you manage the incident?
10. Azure Managed Prometheus ingestion latency spikes to 10+ minutes, delaying alert detection. How do you respond?

---

## Architecture Design Questions

1. How do you design an Azure Managed Prometheus architecture for a multi-cluster AKS environment?
2. How do you architect Prometheus monitoring for a microservices platform with 200+ services?
3. How do you design the Prometheus alerting hierarchy for an SRE team?
4. How do you architect Prometheus for long-term metric retention and historical analysis?
5. How do you design the Prometheus recording rule strategy for a large-scale platform?
6. How do you architect Prometheus for a multi-tenant platform with metric isolation?
7. How do you design the Prometheus scrape configuration for a dynamic AKS environment?
8. How do you architect Prometheus for compliance with data sovereignty requirements?
9. How do you design the Prometheus metric naming convention for a large organization?
10. How do you architect the integration between Prometheus, Grafana, and alerting platforms?

---

## Security Questions

1. How do you implement RBAC for Azure Managed Prometheus metric access?
2. How do you secure Prometheus scrape endpoints in AKS?
3. How do you implement network isolation for Azure Managed Prometheus?
4. How do you audit Azure Managed Prometheus access and queries?
5. How do you prevent unauthorized metric ingestion into Azure Managed Prometheus?
6. How do you implement TLS for Prometheus scrape targets?
7. How do you secure Prometheus remote write endpoints?
8. How do you implement data masking for sensitive metrics in Prometheus?
9. How do you detect and alert on unauthorized Prometheus configuration changes?
10. How do you implement compliance controls for Prometheus metric data?

---

## Cost Optimization Questions

1. What are the cost components of Azure Managed Prometheus?
2. How do you reduce Prometheus metric cardinality to lower ingestion costs?
3. How do you implement metric filtering to reduce Azure Managed Prometheus costs?
4. What is the cost impact of high-cardinality labels in Prometheus?
5. How do you optimize Prometheus recording rules to reduce query costs?
6. How do you monitor and alert on Azure Managed Prometheus ingestion costs?
7. How do you implement metric retention policies to optimize storage costs?
8. How do you right-size Azure Managed Prometheus for your workload?
9. What is the cost difference between Azure Managed Prometheus and self-hosted Prometheus on AKS?
10. How do you use Azure Cost Management to track Prometheus spending?

---

## Hands-On Practical Questions

1. Write a PromQL query to calculate the 5-minute error rate for an HTTP service.
2. How do you configure a ServiceMonitor to scrape metrics from an AKS service?
3. Write a Prometheus recording rule to pre-compute request rate by service.
4. How do you configure Azure Managed Prometheus remote write from a self-hosted Prometheus?
5. Write a PromQL query to calculate p99 latency using histogram metrics.
6. How do you configure custom scrape targets in Azure Managed Prometheus using a ConfigMap?
7. Write a Prometheus alerting rule for high memory utilization in AKS pods.
8. How do you query Azure Managed Prometheus using the Prometheus HTTP API?
9. Write a PromQL query to detect AKS pods with restart count greater than 5 in the last hour.
10. How do you configure metric relabeling to drop high-cardinality labels?

---

## CI/CD Questions

1. How do you manage Prometheus recording rules and alerting rules as code in a CI/CD pipeline?
2. How do you implement Prometheus rule validation in a CI/CD pipeline?
3. How do you deploy Prometheus Operator CRDs using a GitOps workflow?
4. How do you implement automated testing for PromQL queries in a CI/CD pipeline?
5. How do you manage Azure Managed Prometheus configuration as code?
6. How do you implement Prometheus alert rule promotion across environments?
7. How do you validate Prometheus scrape configurations in a CI/CD pipeline?
8. How do you automate Prometheus recording rule deployment using Terraform?
9. How do you implement Prometheus configuration drift detection?
10. How do you manage Prometheus metric naming conventions in a CI/CD pipeline?

---

## Monitoring & Observability Questions

1. How do you implement the four golden signals using Prometheus metrics?
2. How do you configure Prometheus for SLO tracking using error budget burn rate?
3. How do you implement distributed tracing correlation with Prometheus exemplars?
4. How do you configure Prometheus for capacity planning and forecasting?
5. How do you implement Prometheus dashboards for AKS cluster health?
6. How do you configure Prometheus for anomaly detection?
7. How do you implement Prometheus for business metric monitoring?
8. How do you configure Prometheus for multi-dimensional metric analysis?
9. How do you implement Prometheus for infrastructure dependency monitoring?
10. How do you configure Prometheus for security metric monitoring?

---

## Kubernetes Questions

1. How does the Prometheus Operator simplify Prometheus deployment on AKS?
2. What is the difference between ServiceMonitor and PodMonitor in the Prometheus Operator?
3. How do you configure Prometheus to scrape metrics from all pods in a namespace?
4. What Kubernetes metrics does kube-state-metrics expose?
5. How do you configure Prometheus to monitor AKS node-level metrics?
6. What is the difference between cAdvisor metrics and kube-state-metrics?
7. How do you configure Prometheus to monitor AKS control plane metrics?
8. How do you implement Prometheus-based HPA in AKS using custom metrics?
9. How do you configure Prometheus to monitor AKS persistent volume metrics?
10. How do you implement Prometheus monitoring for AKS network policies?

---

## Terraform/IaC Questions

1. How do you provision an Azure Monitor workspace for Managed Prometheus using Terraform?
2. How do you configure Azure Managed Prometheus data collection rules using Terraform?
3. How do you deploy Prometheus Operator and CRDs on AKS using Terraform?
4. How do you configure Azure Managed Prometheus RBAC using Terraform?
5. How do you manage Prometheus recording rules and alerting rules using Terraform?
