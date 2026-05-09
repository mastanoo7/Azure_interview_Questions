# Azure Managed Grafana Interview Questions

---

## Beginner Questions

1. What is Azure Managed Grafana and how does it differ from self-hosted Grafana?
2. What are the pricing tiers available for Azure Managed Grafana?
3. What data sources does Azure Managed Grafana support natively?
4. How do you authenticate to Azure Managed Grafana?
5. What is a Grafana dashboard and how is it structured?
6. What is a Grafana panel and what visualization types are available?
7. What is a Grafana data source and how do you configure one?
8. What is a Grafana variable and how is it used in dashboards?
9. What is the difference between a Grafana alert and an Azure Monitor alert?
10. How does Azure Managed Grafana integrate with Azure Monitor?
11. How does Azure Managed Grafana integrate with Azure Managed Prometheus?
12. What is Grafana Loki and does Azure Managed Grafana support it?
13. What is the difference between Grafana Enterprise and the open-source version?
14. How do you import a Grafana dashboard from Grafana.com?
15. What is a Grafana annotation and how is it used?
16. What is the Grafana Explore feature used for?
17. What is a Grafana folder and how is it used for organization?
18. What is the Grafana API and how is it used?
19. How do you configure Grafana alerting notifications?
20. What is the difference between Grafana time series and stat panels?

---

## Intermediate Questions

1. How does Azure Managed Grafana implement Azure Active Directory integration for authentication?
2. What Grafana roles are available in Azure Managed Grafana and what permissions do they grant?
3. How do you configure Azure Managed Grafana to connect to a Log Analytics workspace?
4. How do you configure Azure Managed Grafana to connect to Azure Managed Prometheus?
5. How do you implement Grafana dashboard as code using JSON model?
6. What is Grafana Unified Alerting and how does it work?
7. How do you configure Grafana alert contact points and notification policies?
8. What is the Grafana mute timing feature and how is it used?
9. How do you configure Grafana to use Azure Key Vault for data source credentials?
10. What is the Grafana provisioning feature and how is it used for automation?
11. How do you configure Grafana dashboard provisioning using config files?
12. What is the Grafana HTTP API and how do you use it to manage dashboards programmatically?
13. How do you configure Grafana to display AKS cluster metrics?
14. What is the Grafana Transformations feature and how is it used?
15. How do you configure Grafana for multi-tenant access with team-based permissions?
16. What is the Grafana Tempo data source and how does it enable distributed tracing?
17. How do you configure Grafana to correlate metrics, logs, and traces?
18. What is the Grafana plugin system and what plugins are available in Azure Managed Grafana?
19. How do you configure Grafana for high-cardinality metric visualization?
20. What is the Grafana state timeline panel and when would you use it?

---

## Advanced Questions

1. How does Azure Managed Grafana implement high availability?
2. What are the Azure Managed Grafana service limits and how do you design around them?
3. How does Azure Managed Grafana handle data source credential security?
4. What is the Grafana query caching feature and how does it improve performance?
5. How does Azure Managed Grafana integrate with Azure Private Link?
6. What is the difference between Grafana alerting and Azure Monitor alerting for AKS workloads?
7. How do you implement Grafana dashboard templating for multi-cluster visibility?
8. What is the Grafana Scenes framework and how does it enable advanced dashboard features?
9. How does Azure Managed Grafana handle zone redundancy?
10. What is the Grafana correlations feature and how does it link different data sources?
11. How do you implement Grafana as a single pane of glass for a multi-cloud environment?
12. What is the Grafana OnCall integration and how does it work with Azure Managed Grafana?
13. How does Azure Managed Grafana implement RBAC at the dashboard and folder level?
14. What is the Grafana service accounts feature and how is it used for automation?
15. How do you implement Grafana dashboard version control and change management?

---

## Scenario-Based Questions

1. Your SRE team needs a single Grafana dashboard showing SLO compliance for 50 microservices in AKS. How do you design this?
2. You need to implement Grafana alerting that integrates with PagerDuty for on-call escalation. How do you configure this?
3. Your organization needs to provide read-only Grafana access to business stakeholders without exposing infrastructure details. How do you implement this?
4. You need to migrate 200 Grafana dashboards from a self-hosted Grafana instance to Azure Managed Grafana. How do you approach this?
5. A Grafana dashboard is showing incorrect data due to a misconfigured query. How do you diagnose and fix this?
6. You need to implement Grafana dashboards that automatically adapt to show data for any AKS cluster selected from a dropdown. How do you implement this?
7. Your team needs to implement GitOps for Grafana dashboard management. How do you design this workflow?
8. You need to implement Grafana alerting with different notification channels for different severity levels. How do you configure this?
9. A compliance requirement mandates that Grafana access must be restricted to specific IP ranges. How do you implement this in Azure Managed Grafana?
10. You need to implement a Grafana dashboard that shows cost metrics alongside performance metrics for AKS workloads. How do you design this?

---

## Troubleshooting Questions

1. Grafana dashboards are showing "No data" despite the data source being configured correctly. How do you diagnose?
2. Grafana alerts are not firing despite the condition being met. How do you troubleshoot?
3. Azure Managed Grafana cannot connect to a Log Analytics workspace. How do you diagnose the connectivity issue?
4. Grafana dashboard performance is slow when querying large datasets. How do you optimize?
5. Grafana user authentication via Azure AD is failing. How do you troubleshoot?
6. Grafana provisioned dashboards are not loading after a configuration change. How do you diagnose?
7. Grafana alert notifications are not being sent to the configured contact point. How do you troubleshoot?
8. Grafana data source queries are returning stale data. How do you investigate?
9. Azure Managed Grafana private endpoint is configured but dashboards cannot load data. How do you diagnose?
10. Grafana dashboard variables are not populating correctly from the data source. How do you troubleshoot?

---

## Production Incident Questions

1. Azure Managed Grafana becomes unavailable during a critical incident, leaving the team without dashboards. How do you respond?
2. A Grafana alert storm generates hundreds of false positive notifications, overwhelming the on-call team. How do you respond?
3. Grafana data source credentials expire, causing all dashboards to show errors. How do you recover?
4. A Grafana dashboard update accidentally breaks the primary SLO monitoring dashboard. How do you recover?
5. Azure Managed Grafana Azure AD integration breaks after a tenant configuration change. How do you recover?
6. Grafana alert contact point configuration change causes all alert notifications to stop. How do you respond?
7. A Grafana plugin update causes dashboard rendering failures. How do you respond?
8. Azure Managed Grafana private link configuration change causes all data sources to become unreachable. How do you recover?
9. Grafana dashboard provisioning failure causes all team dashboards to be deleted. How do you recover?
10. Azure Managed Grafana service degradation causes metric visualization to lag by 30+ minutes. How do you respond?

---

## Architecture Design Questions

1. How do you design an Azure Managed Grafana architecture for a large enterprise with multiple teams?
2. How do you architect Grafana for a multi-cluster AKS monitoring solution?
3. How do you design the Grafana dashboard hierarchy for an SRE platform?
4. How do you architect Grafana alerting for a 24/7 on-call rotation?
5. How do you design Grafana for a multi-tenant platform where each tenant sees only their data?
6. How do you architect Grafana for compliance with SOC 2 audit requirements?
7. How do you design the Grafana data source architecture for a hybrid cloud environment?
8. How do you architect Grafana for disaster recovery?
9. How do you design the Grafana dashboard-as-code workflow for a large team?
10. How do you architect Grafana integration with incident management platforms?

---

## Security Questions

1. How do you implement RBAC in Azure Managed Grafana using Azure AD groups?
2. How do you secure Grafana data source credentials using Azure Key Vault?
3. How do you implement network isolation for Azure Managed Grafana?
4. How do you audit Grafana access and dashboard changes?
5. How do you implement IP allowlisting for Azure Managed Grafana?
6. How do you prevent unauthorized data source access in Grafana?
7. How do you implement Grafana service account security best practices?
8. How do you configure Grafana to comply with data residency requirements?
9. How do you detect and alert on unauthorized Grafana configuration changes?
10. How do you implement Grafana dashboard access control for sensitive metrics?

---

## Cost Optimization Questions

1. What are the cost components of Azure Managed Grafana?
2. How do you optimize Grafana query costs by implementing caching?
3. What is the cost difference between Azure Managed Grafana tiers?
4. How do you optimize Grafana costs by reducing unnecessary data source queries?
5. How do you monitor Azure Managed Grafana usage and costs?
6. What is the cost impact of enabling zone redundancy in Azure Managed Grafana?
7. How do you optimize Grafana dashboard refresh rates to reduce data source load?
8. How do you implement Grafana query optimization to reduce Log Analytics costs?
9. How do you right-size Azure Managed Grafana for your organization?
10. How do you use Azure Cost Management to track Grafana spending?

---

## Hands-On Practical Questions

1. How do you create an Azure Managed Grafana instance using Azure CLI?
2. How do you configure Azure Managed Prometheus as a data source in Grafana?
3. How do you import a Grafana dashboard using the Grafana API?
4. How do you create a Grafana alert rule for AKS pod restart rate?
5. How do you configure Grafana dashboard provisioning using a Git repository?
6. How do you create a Grafana variable that lists all AKS namespaces dynamically?
7. How do you export a Grafana dashboard as JSON for version control?
8. How do you configure Grafana to use Azure AD groups for team-based access?
9. How do you create a Grafana service account and API token for automation?
10. How do you configure Grafana alerting to send notifications to Microsoft Teams?

---

## CI/CD Questions

1. How do you implement Grafana dashboard-as-code in a CI/CD pipeline?
2. How do you automate Grafana dashboard deployment using the Grafana API?
3. How do you implement Grafana configuration validation in a CI/CD pipeline?
4. How do you manage Grafana alert rules as code in a GitOps workflow?
5. How do you implement Grafana dashboard testing in a CI/CD pipeline?
6. How do you automate Grafana data source configuration using Terraform?
7. How do you implement Grafana dashboard promotion across environments?
8. How do you manage Grafana folder and permission structures as code?
9. How do you implement Grafana plugin management in a CI/CD pipeline?
10. How do you automate Grafana organization and team provisioning?

---

## Monitoring & Observability Questions

1. How do you implement the RED method (Rate, Errors, Duration) in Grafana dashboards?
2. How do you create Grafana dashboards for AKS cluster health monitoring?
3. How do you implement SLO dashboards in Grafana using Prometheus metrics?
4. How do you configure Grafana for distributed tracing visualization?
5. How do you implement Grafana dashboards for cost monitoring?
6. How do you configure Grafana for log correlation with metrics?
7. How do you implement Grafana dashboards for security monitoring?
8. How do you create Grafana dashboards for capacity planning?
9. How do you implement Grafana dashboards for incident response?
10. How do you configure Grafana for business KPI monitoring?

---

## Terraform/IaC Questions

1. How do you provision an Azure Managed Grafana instance using Terraform?
2. How do you configure Grafana data sources using Terraform?
3. How do you manage Grafana RBAC role assignments using Terraform?
4. How do you configure Azure Managed Grafana private endpoint using Terraform?
5. How do you manage Grafana dashboard provisioning using Terraform?
