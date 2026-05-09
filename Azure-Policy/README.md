# Azure Policy Interview Questions

---

## Beginner Questions

1. What is Azure Policy and what problem does it solve?
2. What is the difference between Azure Policy and Azure RBAC?
3. What is a policy definition in Azure Policy?
4. What is a policy initiative (policy set) in Azure Policy?
5. What is a policy assignment in Azure Policy?
6. What are the policy effects available in Azure Policy?
7. What is the difference between `Audit` and `Deny` policy effects?
8. What is the `DeployIfNotExists` policy effect and when is it used?
9. What is the `Modify` policy effect in Azure Policy?
10. What is a policy compliance state in Azure Policy?
11. What is the difference between built-in policies and custom policies?
12. What is the Azure Policy compliance dashboard?
13. What is a policy exemption in Azure Policy?
14. What is the difference between a policy exemption and a policy waiver?
15. What is the Azure Policy scope and what levels can policies be assigned at?
16. What is a policy parameter and how is it used?
17. What is the Azure Policy `if` condition and how is it structured?
18. What is the Azure Policy `then` block and what does it define?
19. What is the Azure Policy evaluation cycle and how often does it run?
20. What is the difference between Azure Policy and Azure Blueprints?

---

## Intermediate Questions

1. How do you write a custom Azure Policy definition using JSON?
2. What is the Azure Policy alias and how do you find aliases for resource properties?
3. How do you implement a policy that enforces tagging on all Azure resources?
4. How do you configure Azure Policy for AKS using the Azure Policy add-on?
5. What is the difference between Azure Policy for AKS and Kubernetes admission controllers?
6. How do you implement a policy that enforces private endpoints for Azure Storage?
7. How do you configure policy remediation tasks in Azure Policy?
8. What is the managed identity requirement for `DeployIfNotExists` and `Modify` policies?
9. How do you implement policy exclusions for specific resources?
10. How do you configure Azure Policy to enforce allowed VM SKUs?
11. What is the Azure Policy `field()` function and how is it used?
12. How do you implement a policy that enforces diagnostic settings on all resources?
13. What is the Azure Policy `count` expression and how is it used?
14. How do you implement a policy that enforces network security group rules?
15. How do you configure Azure Policy compliance alerts?
16. What is the difference between policy assignment at the management group vs subscription level?
17. How do you implement Azure Policy for Kubernetes using Gatekeeper?
18. What is the OPA Gatekeeper and how does it relate to Azure Policy for AKS?
19. How do you implement a policy that enforces resource location restrictions?
20. How do you configure Azure Policy to enforce encryption at rest?

---

## Advanced Questions

1. How does Azure Policy implement the evaluation engine and what are the evaluation order rules?
2. What is the Azure Policy `modify` effect and how does it differ from `deployIfNotExists`?
3. How do you implement complex policy conditions using logical operators?
4. What is the Azure Policy `auditIfNotExists` effect and when should you use it?
5. How do you implement policy-driven governance for a multi-subscription enterprise?
6. What is the Azure Policy compliance API and how is it used programmatically?
7. How do you implement Azure Policy for Kubernetes with custom Rego policies?
8. What is the difference between Azure Policy and Defender for Cloud recommendations?
9. How does Azure Policy integrate with Azure Blueprints for governance?
10. What is the Azure Policy `append` effect and when would you use it?
11. How do you implement policy-based resource configuration drift detection?
12. What are the Azure Policy service limits and how do you design around them?
13. How does Azure Policy handle policy conflicts when multiple policies apply to the same resource?
14. What is the Azure Policy `denyAction` effect and how is it used?
15. How do you implement Azure Policy for regulatory compliance frameworks like NIST, CIS, and PCI-DSS?

---

## Scenario-Based Questions

1. Your organization needs to enforce that all AKS clusters must use private endpoints and disable public API server access. How do you implement this with Azure Policy?
2. A compliance requirement mandates that all Azure resources must have specific tags (CostCenter, Environment, Owner). How do you implement and enforce this?
3. You need to implement a policy that automatically deploys diagnostic settings to all new Azure resources. How do you design this?
4. Your organization needs to prevent deployment of resources outside approved Azure regions. How do you implement this?
5. A security audit requires that all Azure Storage accounts must have public blob access disabled. How do you implement and remediate existing non-compliant resources?
6. You need to implement Azure Policy for AKS to enforce that all pods must run as non-root. How do you configure this?
7. Your organization needs to implement a policy that enforces minimum TLS version for all Azure services. How do you design this?
8. A compliance requirement mandates that all Azure Key Vaults must have soft-delete and purge protection enabled. How do you implement this?
9. You need to implement a policy that automatically assigns a managed identity to all Azure VMs. How do you configure this?
10. Your organization needs to implement a policy governance framework for 50 subscriptions across 5 management groups. How do you design this?

---

## Troubleshooting Questions

1. A policy assignment is not showing compliance data for existing resources. How do you diagnose?
2. A `DeployIfNotExists` policy is not triggering remediation. How do you troubleshoot?
3. A policy is blocking resource deployments that should be allowed. How do you diagnose the policy conflict?
4. Azure Policy for AKS is not enforcing constraints on existing pods. How do you troubleshoot?
5. Policy compliance evaluation is showing incorrect results for a resource. How do you diagnose?
6. A policy remediation task is failing. How do you investigate the root cause?
7. Policy exemptions are not being applied correctly. How do you troubleshoot?
8. A custom policy definition has a syntax error. How do you validate and fix it?
9. Policy assignments at the management group level are not being inherited by subscriptions. How do you diagnose?
10. Azure Policy for AKS Gatekeeper constraints are causing pod admission failures. How do you troubleshoot?

---

## Production Incident Questions

1. A new Azure Policy assignment accidentally blocks all resource deployments in production. How do you respond?
2. A policy remediation task accidentally modifies production resources incorrectly. How do you respond?
3. Azure Policy for AKS blocks all pod deployments due to a misconfigured constraint. How do you recover?
4. A policy change causes widespread compliance failures across all subscriptions. How do you respond?
5. A `DeployIfNotExists` policy creates incorrect diagnostic settings on all resources. How do you respond?
6. Azure Policy evaluation causes performance degradation during a large deployment. How do you respond?
7. A policy exemption expires, causing previously compliant resources to become non-compliant. How do you respond?
8. A policy assignment at the wrong scope accidentally affects resources in a different business unit. How do you respond?
9. Policy-driven resource tagging causes cost allocation errors in Azure Cost Management. How do you respond?
10. A policy blocks a critical security patch deployment due to a compliance rule conflict. How do you handle this?

---

## Architecture Design Questions

1. How do you design an Azure Policy governance framework for a large enterprise?
2. How do you architect Azure Policy for a multi-subscription, multi-management group environment?
3. How do you design the Azure Policy initiative structure for regulatory compliance?
4. How do you architect Azure Policy for a DevSecOps pipeline?
5. How do you design the Azure Policy exemption management process?
6. How do you architect Azure Policy for AKS governance at scale?
7. How do you design the Azure Policy remediation strategy for existing non-compliant resources?
8. How do you architect Azure Policy for a multi-tenant platform?
9. How do you design the Azure Policy custom policy library for an enterprise?
10. How do you architect Azure Policy integration with ITSM and change management processes?

---

## Security Questions

1. How do you implement Azure Policy to enforce network security controls?
2. How do you use Azure Policy to enforce encryption standards across all Azure services?
3. How do you implement Azure Policy to enforce identity and access management controls?
4. How do you use Azure Policy to enforce logging and monitoring requirements?
5. How do you implement Azure Policy for CIS Azure Foundations Benchmark compliance?
6. How do you use Azure Policy to enforce data residency requirements?
7. How do you implement Azure Policy to prevent shadow IT resource deployments?
8. How do you use Azure Policy to enforce container security standards in AKS?
9. How do you implement Azure Policy for GDPR compliance?
10. How do you audit Azure Policy configuration changes for compliance?

---

## Cost Optimization Questions

1. How do you use Azure Policy to enforce resource tagging for cost allocation?
2. How do you implement Azure Policy to prevent deployment of expensive VM SKUs?
3. How do you use Azure Policy to enforce auto-shutdown policies for dev/test resources?
4. How do you implement Azure Policy to enforce storage account lifecycle policies?
5. How do you use Azure Policy to detect and alert on cost anomalies?
6. How do you implement Azure Policy to enforce reserved instance usage?
7. How do you use Azure Policy to prevent orphaned resource creation?
8. How do you implement Azure Policy for FinOps governance?
9. How do you use Azure Policy to enforce resource naming conventions for cost tracking?
10. How do you monitor Azure Policy compliance impact on cost optimization?

---

## Hands-On Practical Questions

1. Write a custom Azure Policy definition that enforces a specific tag on all resource groups.
2. How do you create a policy initiative that combines multiple compliance policies?
3. Write an Azure Policy definition that enforces private endpoints for Azure Storage accounts.
4. How do you trigger a policy compliance evaluation scan using Azure CLI?
5. How do you create a policy remediation task using Azure CLI?
6. Write an Azure Policy definition for AKS that enforces pod security standards.
7. How do you export Azure Policy compliance data to a Log Analytics workspace?
8. How do you create a policy exemption for a specific resource using Azure CLI?
9. Write an Azure Policy definition that enforces diagnostic settings on all Azure resources.
10. How do you validate a custom Azure Policy definition using the Azure CLI?

---

## CI/CD Questions

1. How do you manage Azure Policy definitions as code in a CI/CD pipeline?
2. How do you implement Azure Policy validation in a Terraform deployment pipeline?
3. How do you automate Azure Policy assignment using CI/CD?
4. How do you implement Azure Policy compliance reporting in a CI/CD pipeline?
5. How do you test custom Azure Policy definitions in a CI/CD pipeline?
6. How do you implement Azure Policy drift detection in a CI/CD pipeline?
7. How do you manage Azure Policy initiatives as code using Terraform?
8. How do you implement Azure Policy exemption management in a CI/CD workflow?
9. How do you automate Azure Policy remediation tasks in a CI/CD pipeline?
10. How do you implement Azure Policy compliance gates in a deployment pipeline?

---

## Monitoring & Observability Questions

1. How do you monitor Azure Policy compliance across multiple subscriptions?
2. How do you set up alerts for Azure Policy compliance failures?
3. How do you export Azure Policy compliance data to Azure Monitor?
4. How do you track Azure Policy compliance trends over time?
5. How do you monitor Azure Policy remediation task status?
6. How do you implement Azure Policy compliance reporting for executives?
7. How do you detect and alert on Azure Policy configuration changes?
8. How do you monitor Azure Policy evaluation performance?
9. How do you implement Azure Policy compliance dashboards in Grafana?
10. How do you track Azure Policy exemption usage and expiry?

---

## Terraform/IaC Questions

1. How do you manage Azure Policy definitions using Terraform?
2. How do you create Azure Policy initiatives using Terraform?
3. How do you manage Azure Policy assignments at the management group level using Terraform?
4. How do you configure Azure Policy remediation tasks using Terraform?
5. How do you manage Azure Policy exemptions using Terraform?
