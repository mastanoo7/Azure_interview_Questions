# DevOps & SRE Rapid-Fire Interview Questions

> Quick-fire questions for final interview preparation. These are concise, high-signal questions that test breadth and depth across Azure DevOps and SRE disciplines.

---

## SRE Fundamentals

1. What is the difference between SRE and DevOps?
2. What is an SLI, SLO, and SLA? Give an example of each.
3. What is an error budget and how is it calculated?
4. What is the difference between MTTD, MTTA, MTTI, and MTTR?
5. What is toil in SRE and how do you reduce it?
6. What is the SRE concept of "eliminating toil"?
7. What is the difference between a postmortem and a root cause analysis?
8. What is blameless culture in SRE?
9. What is the SRE capacity planning process?
10. What is the difference between reliability and availability?
11. What is the four nines (99.99%) availability in minutes of downtime per year?
12. What is the SRE on-call rotation and what makes it sustainable?
13. What is the difference between a runbook and a playbook?
14. What is the SRE concept of "error budget policy"?
15. What is the difference between proactive and reactive SRE work?
16. What is the SRE "50% rule" for toil?
17. What is the difference between a symptom-based alert and a cause-based alert?
18. What is the SRE concept of "overload" and how do you handle it?
19. What is the difference between graceful degradation and graceful shutdown?
20. What is the SRE concept of "production readiness review"?

---

## Kubernetes Rapid-Fire

1. What is the difference between a Deployment and a StatefulSet?
2. What is the difference between a ConfigMap and a Secret?
3. What happens when a pod's liveness probe fails?
4. What happens when a pod's readiness probe fails?
5. What is the difference between `kubectl delete pod` and `kubectl drain node`?
6. What is a PodDisruptionBudget and why is it important?
7. What is the difference between node affinity and pod affinity?
8. What is a taint and a toleration?
9. What is the difference between `Recreate` and `RollingUpdate` deployment strategies?
10. What is the difference between `maxSurge` and `maxUnavailable` in a rolling update?
11. What is a Kubernetes Operator?
12. What is the difference between a Job and a CronJob?
13. What is a Kubernetes admission webhook?
14. What is the difference between `kubectl apply` and `kubectl create`?
15. What is the difference between a ClusterRole and a Role?
16. What is the Kubernetes garbage collection mechanism?
17. What is the difference between `emptyDir` and `hostPath` volumes?
18. What is a Kubernetes finalizer?
19. What is the difference between `kubectl exec` and `kubectl debug`?
20. What is the Kubernetes resource version and how is it used for optimistic concurrency?

---

## Azure Networking Rapid-Fire

1. What is the difference between a service endpoint and a private endpoint?
2. What is the difference between VNet peering and VPN Gateway?
3. What is the difference between NSG and Azure Firewall?
4. What is the difference between UDR and BGP route propagation?
5. What is the difference between Azure Load Balancer and Application Gateway?
6. What is the difference between Azure Front Door and Traffic Manager?
7. What is the difference between Azure Bastion and JIT VM access?
8. What is the difference between Azure DNS and Azure Private DNS?
9. What is the difference between Azure NAT Gateway and instance-level public IPs?
10. What is the difference between Azure DDoS Basic and Standard protection?
11. What is the difference between Azure Firewall Standard and Premium?
12. What is the difference between a hub-spoke topology and Azure Virtual WAN?
13. What is the difference between ExpressRoute and VPN Gateway?
14. What is the difference between Azure DNS private resolver inbound and outbound endpoints?
15. What is the difference between Azure CNI and kubenet in AKS?

---

## CI/CD Rapid-Fire

1. What is the difference between continuous delivery and continuous deployment?
2. What is the difference between a blue-green deployment and a canary deployment?
3. What is the difference between a feature flag and a feature branch?
4. What is the difference between a rolling deployment and a recreate deployment?
5. What is GitOps and how does it differ from traditional CI/CD?
6. What is the difference between Flux and ArgoCD?
7. What is the difference between Helm and Kustomize?
8. What is the difference between a pipeline template and a reusable workflow?
9. What is the difference between a build artifact and a deployment artifact?
10. What is the difference between a smoke test and an integration test?
11. What is the difference between a pipeline variable and a pipeline parameter?
12. What is the difference between a service connection and a managed identity in Azure DevOps?
13. What is OIDC and how is it used for keyless authentication in GitHub Actions?
14. What is the difference between a self-hosted runner and a GitHub-hosted runner?
15. What is the difference between `needs` and `dependsOn` in pipeline YAML?

---

## Observability Rapid-Fire

1. What is the difference between a metric and a log?
2. What is the difference between a counter and a gauge in Prometheus?
3. What is the difference between a histogram and a summary in Prometheus?
4. What is the `rate()` function in PromQL used for?
5. What is the difference between `increase()` and `rate()` in PromQL?
6. What is the difference between instant vector and range vector in PromQL?
7. What is the difference between Azure Monitor metrics and Azure Monitor logs?
8. What is the difference between Container Insights and Managed Prometheus for AKS?
9. What is the difference between a recording rule and an alerting rule in Prometheus?
10. What is the difference between a Grafana panel and a Grafana dashboard?
11. What is the difference between a Grafana data source and a Grafana plugin?
12. What is the difference between structured logging and unstructured logging?
13. What is the difference between tracing and profiling?
14. What is the difference between a span and a trace in distributed tracing?
15. What is the difference between OpenTelemetry and OpenTracing?
16. What is the four golden signals?
17. What is the USE method?
18. What is the RED method?
19. What is the difference between a symptom-based alert and a cause-based alert?
20. What is the difference between dynamic thresholds and static thresholds in Azure Monitor?

---

## Security Rapid-Fire

1. What is the difference between authentication and authorization?
2. What is the difference between RBAC and ABAC?
3. What is the difference between a managed identity and a service principal?
4. What is the difference between system-assigned and user-assigned managed identity?
5. What is workload identity in AKS?
6. What is the difference between Azure Key Vault access policies and Azure RBAC?
7. What is the difference between a secret, a key, and a certificate in Key Vault?
8. What is the difference between soft-delete and purge protection in Key Vault?
9. What is the difference between Defender for Cloud CSPM and CWPP?
10. What is the difference between Defender for Cloud and Microsoft Sentinel?
11. What is the difference between Azure Policy Audit and Deny effects?
12. What is the difference between Azure Policy and Azure Blueprints?
13. What is the difference between Pod Security Admission and OPA Gatekeeper?
14. What is the difference between network segmentation and microsegmentation?
15. What is zero trust and how does it apply to Azure?

---

## Cost Management Rapid-Fire

1. What is the difference between a reservation and a savings plan?
2. What is the difference between Azure Hybrid Benefit and Azure Reserved Instances?
3. What is the difference between Hot, Cool, and Archive storage tiers?
4. What is the difference between LRS, ZRS, GRS, and GZRS?
5. What is the difference between actual cost and amortized cost in Azure Cost Management?
6. What is the difference between a budget and a cost alert?
7. What is FinOps and what are its three phases?
8. What is the difference between chargeback and showback?
9. What is the Azure Advisor and how does it help with cost optimization?
10. What is the difference between Azure Cost Management and Azure Billing?

---

## Architecture Rapid-Fire

1. What is the difference between RPO and RTO?
2. What is the difference between active-active and active-passive HA?
3. What is the difference between horizontal scaling and vertical scaling?
4. What is the difference between a microservices architecture and a monolithic architecture?
5. What is the difference between synchronous and asynchronous communication?
6. What is the circuit breaker pattern?
7. What is the bulkhead pattern?
8. What is the saga pattern?
9. What is the outbox pattern?
10. What is the difference between eventual consistency and strong consistency?
11. What is the CAP theorem?
12. What is the difference between a queue and a topic in messaging?
13. What is the difference between at-least-once and exactly-once delivery?
14. What is the difference between push and pull models in messaging?
15. What is the difference between a service mesh and an API gateway?

---

## Terraform/IaC Rapid-Fire

1. What is the difference between `terraform plan` and `terraform apply`?
2. What is the difference between `terraform import` and `terraform state mv`?
3. What is the difference between a Terraform module and a Terraform resource?
4. What is the difference between `count` and `for_each` in Terraform?
5. What is the difference between `locals` and `variables` in Terraform?
6. What is the difference between `data` sources and `resource` blocks in Terraform?
7. What is the Terraform state and why is remote state important?
8. What is the difference between Terraform workspaces and separate state files?
9. What is the difference between `terraform taint` and `terraform replace`?
10. What is the difference between Terraform and Bicep for Azure IaC?
11. What is the difference between `depends_on` and implicit dependencies in Terraform?
12. What is the Terraform provider and how does it work?
13. What is the difference between `terraform destroy` and `terraform apply -destroy`?
14. What is the Terraform backend and what options are available for Azure?
15. What is the difference between Terraform Cloud and Terraform Enterprise?

---

## Scenario Rapid-Fire

1. Your AKS cluster is at 95% node capacity and pods are pending. What do you do first?
2. Your production deployment just caused a 500% increase in error rate. What is your first action?
3. A Key Vault secret expires in 2 hours and your application will break. What do you do?
4. Your Log Analytics workspace hits the daily ingestion cap. What are the immediate impacts?
5. A developer commits a secret to a public GitHub repository. What is your immediate response?
6. Your Azure Firewall blocks a critical business application. How do you resolve this quickly?
7. Your AKS cluster upgrade fails halfway through. What do you do?
8. A Service Bus queue has 1 million messages in the DLQ. How do you approach this?
9. Your Grafana dashboards show no data after a network change. What do you check first?
10. Azure Cost Management shows a 300% cost spike this month. What is your investigation approach?
11. A pod is in `Terminating` state for 30 minutes. What do you do?
12. Your CI/CD pipeline is blocked because the self-hosted agent pool is exhausted. What do you do?
13. An Azure Policy blocks a critical security patch deployment. How do you handle this?
14. Your Application Gateway WAF is blocking legitimate API traffic. What is your immediate action?
15. A Terraform apply accidentally destroys a production database. What is your response?

---

## Leadership & Process Rapid-Fire

1. How do you measure the effectiveness of an SRE team?
2. How do you prioritize reliability work vs feature development?
3. How do you build a culture of blameless postmortems?
4. How do you define and communicate SLOs to non-technical stakeholders?
5. How do you handle on-call burnout in an SRE team?
6. How do you implement a production readiness review process?
7. How do you measure and reduce toil in an SRE team?
8. How do you handle a situation where development velocity conflicts with reliability?
9. How do you implement a change management process for production changes?
10. How do you build observability culture in a development team?
