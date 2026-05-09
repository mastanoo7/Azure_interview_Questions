# Azure Load Balancer Interview Questions

---

## Beginner Questions

1. What is Azure Load Balancer and what problem does it solve?
2. What is the difference between Azure Load Balancer and Azure Application Gateway?
3. What are the two SKUs of Azure Load Balancer and how do they differ?
4. What is a frontend IP configuration in Azure Load Balancer?
5. What is a backend pool in Azure Load Balancer?
6. What is a health probe in Azure Load Balancer and why is it important?
7. What is a load balancing rule in Azure Load Balancer?
8. What is the difference between a public load balancer and an internal load balancer?
9. What is session persistence (sticky sessions) in Azure Load Balancer?
10. What is the default load balancing algorithm used by Azure Load Balancer?
11. What is an inbound NAT rule in Azure Load Balancer?
12. What is an outbound rule in Azure Load Balancer?
13. What is the difference between Layer 4 and Layer 7 load balancing?
14. What protocols does Azure Load Balancer support?
15. What is the difference between TCP and HTTP health probes in Azure Load Balancer?
16. What is a floating IP (Direct Server Return) in Azure Load Balancer?
17. What is the idle timeout setting in Azure Load Balancer and what is the default value?
18. What is HA ports in Azure Load Balancer and when would you use them?
19. What is the difference between Standard and Basic SKU in terms of SLA?
20. What is a NAT gateway and how does it relate to Azure Load Balancer?

---

## Intermediate Questions

1. How does Azure Load Balancer implement the 5-tuple hash for load distribution?
2. What is the difference between hash-based and session persistence distribution modes?
3. How do you configure zone-redundant load balancing in Azure Load Balancer Standard?
4. What is the difference between zonal and zone-redundant frontend IP configurations?
5. How do you configure outbound SNAT rules in Azure Load Balancer?
6. What is SNAT port exhaustion and how do you prevent it?
7. How do you configure Azure Load Balancer for SQL Server Always On Availability Groups?
8. What is the difference between load balancing rules and inbound NAT rules?
9. How do you configure health probes for applications that require custom health check endpoints?
10. How does Azure Load Balancer handle backend pool members that fail health probes?
11. What is the difference between backend pool membership by IP address and by NIC?
12. How do you configure Azure Load Balancer for cross-region load balancing?
13. What is the Azure Cross-Region Load Balancer and how does it work?
14. How do you configure Azure Load Balancer for AKS services of type LoadBalancer?
15. What is the difference between internal and external load balancers in AKS?
16. How do you configure multiple frontend IPs on a single Azure Load Balancer?
17. What is the impact of enabling floating IP on Azure Load Balancer?
18. How do you configure Azure Load Balancer for UDP traffic?
19. What is the difference between TCP reset on idle and connection draining?
20. How do you configure backend pool with virtual machine scale sets?

---

## Advanced Questions

1. How does Azure Load Balancer implement high availability without a dedicated HA pair?
2. What is the Azure Load Balancer data plane architecture and how does it achieve scale?
3. How does Azure Load Balancer handle asymmetric routing scenarios?
4. What are the SNAT port allocation limits per backend instance and how do you calculate required ports?
5. How does Azure Load Balancer implement connection tracking for stateful protocols?
6. What is the difference between Azure Load Balancer and Azure Traffic Manager in terms of architecture?
7. How does Azure Load Balancer integrate with Azure Firewall in a hub-spoke topology?
8. What is the impact of enabling TCP reset on idle connections in Azure Load Balancer?
9. How does Azure Load Balancer handle backend pool members across availability zones?
10. What are the limitations of Azure Load Balancer Basic SKU that make Standard SKU necessary for production?
11. How does Azure Load Balancer handle IPv6 dual-stack configurations?
12. What is the difference between global and regional load balancers in Azure?
13. How does Azure Load Balancer interact with Azure DDoS Protection?
14. What are the performance limits of Azure Load Balancer Standard SKU?
15. How does Azure Load Balancer handle connection reuse and keep-alive?

---

## Scenario-Based Questions

1. Your application behind Azure Load Balancer is experiencing SNAT port exhaustion during peak traffic. How do you diagnose and resolve this?
2. You need to implement a highly available SQL Server cluster in Azure using Azure Load Balancer. How do you configure this?
3. Your AKS cluster needs both internal and external load balancers for different services. How do you configure this?
4. You need to implement a multi-region active-active architecture using Azure Load Balancer. How do you design this?
5. An application requires session persistence but also needs to scale horizontally. How do you configure Azure Load Balancer to support this?
6. You need to migrate from Basic SKU to Standard SKU Azure Load Balancer with zero downtime. How do you plan this migration?
7. Your backend VMs are passing health probes but users are still experiencing connection failures. How do you investigate?
8. You need to implement a blue-green deployment strategy using Azure Load Balancer. How do you configure this?
9. An application requires UDP load balancing with health checks. How do you configure Azure Load Balancer for this?
10. You need to expose multiple services on different ports using a single public IP through Azure Load Balancer. How do you configure this?

---

## Troubleshooting Questions

1. Backend pool members are marked as unhealthy despite the application running correctly. How do you diagnose this?
2. Azure Load Balancer is not distributing traffic evenly across backend pool members. How do you investigate?
3. Connections to the load balancer are timing out intermittently. How do you diagnose the root cause?
4. SNAT failures are causing connection errors for outbound traffic. How do you diagnose and resolve?
5. Health probe traffic is being blocked by NSG rules. How do you identify and fix this?
6. Azure Load Balancer is not failing over to healthy backend members when one fails. How do you troubleshoot?
7. Floating IP configuration is causing connectivity issues. How do you diagnose?
8. Outbound rules are not working as expected for backend pool members. How do you troubleshoot?
9. Cross-region load balancer is not routing traffic to the secondary region. How do you diagnose?
10. Load balancer metrics show healthy backends but application is returning errors. How do you investigate?

---

## Production Incident Questions

1. Azure Load Balancer stops routing traffic to all backend pool members during a deployment. How do you respond?
2. SNAT port exhaustion causes widespread connection failures during a traffic spike. What is your incident response?
3. A health probe misconfiguration causes all backend members to be marked unhealthy, taking down the application. How do you recover?
4. Azure Load Balancer Standard SKU is accidentally deleted in production. How do you recover?
5. A network security group change blocks health probe traffic, causing cascading failures. How do you respond?
6. Backend pool members are being removed from the pool during an auto-scaling event, causing connection drops. How do you handle this?
7. Cross-region load balancer fails to failover during a regional outage. What is your incident response?
8. Load balancer configuration drift causes inconsistent behavior between environments. How do you detect and remediate?
9. An outbound rule change causes all backend VMs to lose internet connectivity. How do you recover?
10. Load balancer frontend IP is accidentally reassigned, causing DNS resolution failures. How do you respond?

---

## Architecture Design Questions

1. How do you design a highly available multi-tier application architecture using Azure Load Balancer?
2. How do you architect Azure Load Balancer for a global application with regional failover?
3. How do you design the load balancing strategy for a microservices architecture in AKS?
4. How do you architect Azure Load Balancer for a financial services application with strict latency requirements?
5. How do you design the outbound connectivity architecture for a large-scale AKS cluster?
6. How do you architect Azure Load Balancer for a hybrid cloud scenario?
7. How do you design load balancing for a stateful application that requires session persistence?
8. How do you architect Azure Load Balancer for a multi-tenant SaaS platform?
9. How do you design the health check strategy for a complex multi-component application?
10. How do you architect Azure Load Balancer for compliance with PCI-DSS requirements?

---

## Security Questions

1. How do you secure Azure Load Balancer using NSGs?
2. What are the security implications of using Basic SKU vs Standard SKU Azure Load Balancer?
3. How do you implement DDoS protection for applications behind Azure Load Balancer?
4. How do you audit Azure Load Balancer configuration changes?
5. How do you implement network-level access control for Azure Load Balancer?
6. What are the security considerations for floating IP configuration in Azure Load Balancer?
7. How do you secure outbound traffic from backend pool members?
8. How do you implement IP-based access restrictions using Azure Load Balancer?
9. How do you monitor Azure Load Balancer for security anomalies?
10. How do you implement compliance controls for Azure Load Balancer in a regulated environment?

---

## Cost Optimization Questions

1. What are the cost components of Azure Load Balancer Standard SKU?
2. How do you optimize SNAT port usage to avoid unnecessary scale-out?
3. What is the cost difference between Azure Load Balancer and Azure Application Gateway for simple HTTP load balancing?
4. How do you optimize Azure Load Balancer costs for a dev/test environment?
5. How do you monitor and alert on Azure Load Balancer data processing costs?
6. What is the cost impact of enabling zone redundancy in Azure Load Balancer?
7. How do you optimize outbound data transfer costs using Azure Load Balancer?
8. What are the cost implications of using multiple frontend IPs?
9. How do you right-size Azure Load Balancer for your workload?
10. How do you use Azure Cost Management to track load balancer spending?

---

## Hands-On Practical Questions

1. Write the Azure CLI command to create a Standard SKU public load balancer with a health probe and load balancing rule.
2. How do you add a VM to an Azure Load Balancer backend pool using Azure CLI?
3. How do you configure a health probe for a custom HTTP endpoint in Azure Load Balancer?
4. Write the Azure CLI command to create an inbound NAT rule for SSH access.
5. How do you configure outbound rules to prevent SNAT port exhaustion?
6. How do you view Azure Load Balancer health probe status using Azure CLI?
7. How do you configure session persistence on an Azure Load Balancer rule?
8. How do you enable diagnostic logs for Azure Load Balancer?
9. How do you configure Azure Load Balancer for an AKS internal service?
10. How do you migrate a Basic SKU load balancer to Standard SKU using Azure CLI?

---

## CI/CD Questions

1. How do you manage Azure Load Balancer configuration as code using Terraform?
2. How do you implement automated health check validation in a deployment pipeline?
3. How do you implement zero-downtime deployments using Azure Load Balancer connection draining?
4. How do you automate backend pool membership changes during deployments?
5. How do you validate load balancer configuration in a CI/CD pipeline?
6. How do you implement canary deployments using Azure Load Balancer weighted routing?
7. How do you automate load balancer rule changes as part of a feature flag deployment?
8. How do you test load balancer failover in an automated pipeline?
9. How do you implement infrastructure drift detection for Azure Load Balancer?
10. How do you manage load balancer configuration across multiple environments?

---

## Monitoring & Observability Questions

1. What metrics does Azure Load Balancer expose through Azure Monitor?
2. How do you monitor SNAT port utilization and alert on exhaustion?
3. How do you monitor health probe status for backend pool members?
4. How do you set up alerts for Azure Load Balancer availability?
5. How do you monitor data path availability for Azure Load Balancer?
6. How do you use Azure Monitor to track load balancer throughput and connection counts?
7. How do you monitor outbound connection failures in Azure Load Balancer?
8. How do you implement end-to-end monitoring for applications behind Azure Load Balancer?
9. How do you correlate load balancer metrics with application performance metrics?
10. How do you set up a dashboard for Azure Load Balancer operational health?

---

## Networking Questions

1. How does Azure Load Balancer implement the 5-tuple hash algorithm?
2. What is the difference between TCP and UDP load balancing behavior in Azure Load Balancer?
3. How does Azure Load Balancer handle connection draining during backend pool changes?
4. What is the role of the AzureLoadBalancer service tag in NSG rules?
5. How does Azure Load Balancer handle IPv6 traffic?
6. What is the difference between direct server return and standard NAT in Azure Load Balancer?
7. How does Azure Load Balancer interact with Azure Virtual Network routing?
8. What are the network bandwidth limits for Azure Load Balancer?
9. How does Azure Load Balancer handle fragmented packets?
10. What is the impact of MTU settings on Azure Load Balancer performance?

---

## Terraform/IaC Questions

1. How do you provision an Azure Load Balancer with backend pool and health probes using Terraform?
2. How do you manage Azure Load Balancer rules and NAT rules using Terraform?
3. How do you configure outbound rules for SNAT in Terraform?
4. How do you implement Azure Load Balancer for AKS using Terraform?
5. How do you handle Azure Load Balancer SKU migration in Terraform without downtime?
