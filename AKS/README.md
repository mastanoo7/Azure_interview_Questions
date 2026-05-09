# Azure Kubernetes Service (AKS) Interview Questions

---

## Beginner Questions

1. What is Azure Kubernetes Service (AKS) and how does it differ from self-managed Kubernetes?
2. What are the main components of an AKS cluster?
3. What is a node pool in AKS and why would you use multiple node pools?
4. What is the difference between a system node pool and a user node pool in AKS?
5. How do you create an AKS cluster using the Azure CLI?
6. What Kubernetes versions are supported in AKS and how do you check available versions?
7. What is the AKS control plane and who manages it?
8. What is `kubectl` and how do you configure it to connect to an AKS cluster?
9. What is a Pod in Kubernetes and how does it relate to AKS?
10. What is a Deployment in Kubernetes and how is it used in AKS?
11. What is a Service in Kubernetes and what types are available in AKS?
12. What is a Namespace in Kubernetes and how is it used in AKS?
13. What is a ConfigMap and how is it used in AKS?
14. What is a Secret in Kubernetes and how does AKS handle secrets?
15. What is the difference between a ReplicaSet and a Deployment?
16. What is a DaemonSet and when would you use one in AKS?
17. What is a StatefulSet and when is it preferred over a Deployment in AKS?
18. What is a PersistentVolume (PV) and PersistentVolumeClaim (PVC) in AKS?
19. What storage classes are available by default in AKS?
20. What is the Azure CNI network plugin and how does it differ from kubenet?

---

## Intermediate Questions

1. How does AKS handle cluster upgrades and what is the upgrade process?
2. What is the difference between in-place upgrade and blue-green upgrade in AKS?
3. How do you configure autoscaling in AKS and what are the different autoscaler types?
4. What is the Cluster Autoscaler in AKS and how does it work?
5. What is the Horizontal Pod Autoscaler (HPA) and how do you configure it?
6. What is the Vertical Pod Autoscaler (VPA) and when should you use it over HPA?
7. How does AKS integrate with Azure Active Directory for authentication?
8. What is Azure RBAC for Kubernetes and how does it differ from Kubernetes RBAC?
9. How do you configure pod identity in AKS using Workload Identity?
10. What is Azure CNI Overlay and when would you use it?
11. How does AKS integrate with Azure Container Registry (ACR)?
12. What is the AKS managed identity and what permissions does it need?
13. How do you configure ingress in AKS and what ingress controllers are available?
14. What is the Application Routing add-on in AKS?
15. How do you configure TLS termination in AKS ingress?
16. What is Azure Key Vault Provider for Secrets Store CSI Driver and how is it configured?
17. How do you configure resource requests and limits in AKS pods?
18. What is a LimitRange and ResourceQuota in Kubernetes?
19. How do you configure pod disruption budgets (PDB) in AKS?
20. What is the difference between node taints, tolerations, and node affinity in AKS?
21. How do you configure network policies in AKS?
22. What is Azure Policy for AKS and how does it enforce governance?
23. How do you enable monitoring for AKS using Azure Monitor?
24. What is Container Insights and how does it work with AKS?
25. How do you configure log collection from AKS pods?

---

## Advanced Questions

1. How does the AKS control plane communicate with worker nodes and what ports are used?
2. What is the AKS node image upgrade process and how does it differ from cluster upgrade?
3. How does AKS handle etcd backups and disaster recovery?
4. What is the AKS Uptime SLA and what conditions must be met to qualify?
5. How does AKS implement pod security using Pod Security Admission (PSA)?
6. What is the difference between Azure CNI, Azure CNI Overlay, and Azure CNI Powered by Cilium?
7. How does Cilium network policy differ from standard Kubernetes network policy in AKS?
8. What is eBPF and how does it improve networking performance in AKS with Cilium?
9. How do you implement multi-tenancy in AKS at the namespace and node pool level?
10. What is the AKS stop/start feature and what are its limitations?
11. How does AKS handle spot node pools and what eviction policies are available?
12. What is the KEDA (Kubernetes Event-Driven Autoscaling) add-on and how is it configured?
13. How do you implement GitOps with Flux v2 on AKS?
14. What is the AKS Fleet Manager and how does it manage multi-cluster deployments?
15. How does AKS handle Windows node pools and what are the limitations?
16. What is the difference between ephemeral OS disks and managed OS disks in AKS?
17. How do you configure ultra disks and NVMe storage in AKS?
18. What is the AKS node auto-provisioning feature?
19. How does AKS handle IPv6 and dual-stack networking?
20. What is the difference between private AKS clusters and public AKS clusters?

---

## Scenario-Based Questions

1. Your AKS cluster is running 500 pods and you need to upgrade from Kubernetes 1.27 to 1.29 with zero downtime. How do you plan and execute this upgrade?
2. A critical microservice in AKS is experiencing intermittent OOMKilled errors during peak traffic. How do you diagnose and resolve this?
3. Your team needs to deploy a multi-region AKS setup with active-active traffic distribution. How do you architect this solution?
4. A developer accidentally deleted a production namespace containing stateful workloads. What is your recovery procedure?
5. Your AKS cluster nodes are consistently running at 90% CPU utilization. How do you investigate and remediate this?
6. You need to migrate a legacy application from VMs to AKS with minimal downtime. What is your migration strategy?
7. Your AKS cluster is in a private VNet and CI/CD pipelines cannot reach the API server. How do you resolve this?
8. A security audit requires all AKS workloads to run as non-root with read-only root filesystems. How do you enforce this?
9. Your AKS cluster needs to support GPU workloads for ML training jobs alongside regular web workloads. How do you design the node pool strategy?
10. You need to implement a blue-green deployment strategy for a critical API service in AKS. How do you implement this using native Kubernetes primitives?

---

## Troubleshooting Questions

1. A pod is stuck in `Pending` state. What are the possible causes and how do you diagnose them?
2. A pod is stuck in `CrashLoopBackOff`. What steps do you take to diagnose the root cause?
3. Nodes in your AKS cluster show `NotReady` status. How do you investigate and remediate?
4. Your AKS ingress is returning 502 Bad Gateway errors. How do you troubleshoot?
5. Pods are failing to pull images from ACR with `ImagePullBackOff`. What are the possible causes?
6. DNS resolution is failing inside AKS pods. How do you diagnose CoreDNS issues?
7. Your HPA is not scaling pods despite high CPU utilization. What do you check?
8. Network policies are blocking traffic between pods unexpectedly. How do you debug?
9. PersistentVolumeClaims are stuck in `Pending` state. What are the possible causes?
10. AKS cluster upgrade is failing at a specific node pool. How do you diagnose and recover?

---

## Production Incident Questions

1. Your production AKS cluster API server becomes unreachable during business hours. What is your immediate response and recovery plan?
2. A misconfigured deployment causes all pods in a critical namespace to restart simultaneously. How do you handle this incident?
3. A node pool runs out of IP addresses due to Azure CNI exhaustion. How do you resolve this in production?
4. A rogue pod is consuming all cluster resources causing a noisy neighbor problem. How do you identify and isolate it?
5. Your AKS cluster experiences a cascading failure due to a misconfigured network policy blocking health checks. How do you recover?
6. A certificate used by the ingress controller expires causing all HTTPS traffic to fail. What is your incident response?
7. The cluster autoscaler is not scaling down nodes, causing excessive cloud spend. How do you investigate and fix this?
8. A Kubernetes secret containing database credentials is accidentally exposed in a public Git repository. What is your incident response?
9. AKS node disk pressure causes pod evictions across the cluster. How do you respond and prevent recurrence?
10. A failed AKS upgrade leaves the cluster in a degraded state with mixed Kubernetes versions. How do you recover?

---

## Architecture Design Questions

1. How do you design a multi-region AKS architecture for a financial services application with RPO < 1 minute?
2. How do you architect AKS for a multi-tenant SaaS platform with strict tenant isolation?
3. What is your approach to designing node pool strategy for a mixed workload AKS cluster?
4. How do you design the networking architecture for AKS in a hub-spoke topology?
5. How do you architect a zero-trust security model for AKS workloads?
6. How do you design a GitOps-based deployment pipeline for AKS across multiple environments?
7. How do you architect AKS for compliance with PCI-DSS requirements?
8. How do you design the storage architecture for stateful workloads in AKS?
9. How do you architect AKS cluster autoscaling for unpredictable traffic patterns?
10. How do you design an AKS platform for a microservices architecture with 200+ services?

---

## Security Questions

1. How do you implement workload identity in AKS and why is it preferred over pod-managed identity?
2. What is the AKS security baseline and how do you enforce it?
3. How do you implement image scanning in the AKS deployment pipeline?
4. What are the security implications of using `hostNetwork: true` in AKS pods?
5. How do you restrict egress traffic from AKS pods using Azure Firewall?
6. What is the difference between Kubernetes RBAC and Azure RBAC in AKS?
7. How do you implement secrets rotation for AKS workloads using Key Vault?
8. What is the AKS CIS benchmark and how do you validate compliance?
9. How do you prevent privilege escalation in AKS using Pod Security Admission?
10. How do you audit Kubernetes API server access in AKS?

---

## Cost Optimization Questions

1. How do you use spot node pools in AKS to reduce compute costs?
2. What is the AKS start/stop feature and how does it help with cost optimization?
3. How do you right-size AKS node pools based on actual workload utilization?
4. What is the impact of over-provisioning resource requests on AKS cluster costs?
5. How do you implement namespace-level cost allocation in AKS?
6. How do you use Azure Cost Management to track AKS spending?
7. What are the cost implications of using Azure CNI vs kubenet in AKS?
8. How do you optimize AKS storage costs for persistent volumes?
9. How do you use KEDA to scale down to zero and reduce costs for event-driven workloads?
10. What is the cost difference between AKS Uptime SLA enabled and disabled clusters?

---

## Hands-On Practical Questions

1. Write the `kubectl` command to get all pods across all namespaces sorted by restart count.
2. How do you perform a rolling restart of a deployment in AKS without downtime?
3. Write a Kubernetes manifest for a Deployment with resource limits, liveness probe, and readiness probe.
4. How do you exec into a running pod in AKS for debugging?
5. How do you copy files to and from a running AKS pod?
6. How do you drain a node in AKS before maintenance?
7. Write the Azure CLI command to upgrade an AKS cluster to a specific Kubernetes version.
8. How do you view the logs of a crashed pod that has already restarted?
9. How do you port-forward a service in AKS for local debugging?
10. How do you create a Kubernetes secret from an Azure Key Vault secret using the CSI driver?

---

## CI/CD Questions

1. How do you integrate AKS deployments into an Azure DevOps pipeline?
2. What is the recommended approach for storing Kubernetes manifests in a CI/CD pipeline?
3. How do you implement canary deployments in AKS using a CI/CD pipeline?
4. How do you manage environment-specific configurations in AKS CI/CD pipelines?
5. How do you implement rollback in an AKS CI/CD pipeline?
6. What is the role of Helm in AKS CI/CD pipelines?
7. How do you implement GitOps with ArgoCD or Flux in AKS?
8. How do you handle database migrations in an AKS CI/CD pipeline?
9. How do you implement approval gates for production AKS deployments in Azure DevOps?
10. How do you validate Kubernetes manifests in a CI/CD pipeline before deployment?

---

## Monitoring & Observability Questions

1. How do you configure Azure Monitor Container Insights for AKS?
2. What metrics does Container Insights collect from AKS by default?
3. How do you create custom alerts for AKS using Azure Monitor?
4. How do you configure Managed Prometheus with AKS?
5. What is the difference between Container Insights and Managed Prometheus for AKS monitoring?
6. How do you implement distributed tracing for AKS microservices?
7. How do you monitor AKS node-level metrics like disk I/O and network throughput?
8. How do you set up SLO-based alerting for AKS workloads?
9. How do you correlate AKS pod logs with application traces in Azure Monitor?
10. How do you monitor AKS control plane logs and what log categories are available?

---

## Kubernetes Questions

1. How does the Kubernetes scheduler work and how do you influence scheduling decisions in AKS?
2. What is the difference between node affinity, pod affinity, and pod anti-affinity?
3. How does Kubernetes handle pod eviction and what are the eviction thresholds?
4. What is the role of the kubelet in AKS node management?
5. How does Kubernetes service discovery work with CoreDNS in AKS?
6. What is the difference between ClusterIP, NodePort, LoadBalancer, and ExternalName services?
7. How does Kubernetes handle rolling updates and what parameters control the update strategy?
8. What is a Kubernetes Operator and how would you use one in AKS?
9. How does Kubernetes handle resource quotas and limit ranges at the namespace level?
10. What is the Kubernetes admission controller and how is it used in AKS?

---

## Networking Questions

1. How does pod-to-pod communication work in AKS with Azure CNI?
2. What is the difference between Azure CNI and Azure CNI Overlay in terms of IP address consumption?
3. How do you configure a private AKS cluster with private endpoint?
4. How does AKS integrate with Azure Application Gateway as an ingress controller?
5. What is the AKS egress lockdown pattern and how is it implemented?
6. How do you configure DNS for AKS pods to resolve on-premises hostnames?
7. What is the difference between internal and external load balancers in AKS?
8. How do you implement service mesh in AKS using Istio or Linkerd?
9. How does AKS handle outbound connectivity and what are the outbound type options?
10. How do you configure network policies to implement a zero-trust network model in AKS?

---

## Terraform/IaC Questions

1. How do you provision an AKS cluster using Terraform with best practices?
2. How do you manage AKS node pool scaling with Terraform without destroying and recreating the cluster?
3. How do you handle AKS cluster upgrades in Terraform without causing downtime?
4. How do you configure AKS RBAC and Azure AD integration using Terraform?
5. How do you manage AKS secrets and sensitive configuration in Terraform state?
6. How do you use Terraform modules to create reusable AKS cluster configurations?
7. How do you implement drift detection for AKS Terraform configurations in a CI/CD pipeline?
8. How do you manage multiple AKS environments (dev, staging, prod) using Terraform workspaces?
9. How do you configure AKS add-ons like Container Insights and Key Vault CSI driver using Terraform?
10. How do you handle Terraform state locking for AKS deployments in a team environment?
