# Azure DevOps Interview Questions

---

## Beginner Questions

1. What is Azure DevOps and what are its main components?
2. What is the difference between Azure DevOps Services and Azure DevOps Server?
3. What is an Azure DevOps organization and how is it structured?
4. What is an Azure DevOps project and what does it contain?
5. What is Azure Repos and what version control systems does it support?
6. What is Azure Pipelines and what is its primary purpose?
7. What is the difference between a classic pipeline and a YAML pipeline in Azure DevOps?
8. What is an Azure DevOps agent and what types are available?
9. What is the difference between a Microsoft-hosted agent and a self-hosted agent?
10. What is Azure Boards and what work item types does it support?
11. What is Azure Artifacts and what package types does it support?
12. What is Azure Test Plans and how is it used?
13. What is a pipeline trigger in Azure DevOps?
14. What is a pipeline stage in Azure DevOps?
15. What is a pipeline job in Azure DevOps?
16. What is a pipeline step in Azure DevOps?
17. What is a service connection in Azure DevOps?
18. What is a variable group in Azure DevOps?
19. What is a pipeline environment in Azure DevOps?
20. What is the difference between a build pipeline and a release pipeline in Azure DevOps?

---

## Intermediate Questions

1. How do you implement multi-stage YAML pipelines in Azure DevOps?
2. How do you configure pipeline approvals and gates in Azure DevOps?
3. What is the difference between pipeline variables, variable groups, and pipeline parameters?
4. How do you implement pipeline templates in Azure DevOps?
5. What is the difference between `extends` templates and `include` templates in Azure DevOps?
6. How do you configure Azure DevOps to deploy to AKS?
7. How do you implement environment-specific deployments in Azure DevOps?
8. What is a deployment job in Azure DevOps and how does it differ from a regular job?
9. What are deployment strategies available in Azure DevOps deployment jobs?
10. How do you configure Azure DevOps to use Azure Key Vault for secrets?
11. How do you implement conditional execution in Azure DevOps pipelines?
12. What is the `dependsOn` keyword in Azure DevOps YAML pipelines?
13. How do you configure parallel jobs in Azure DevOps?
14. How do you implement matrix builds in Azure DevOps?
15. What is the Azure DevOps REST API and how is it used?
16. How do you configure branch policies in Azure Repos?
17. What is a pull request policy in Azure DevOps?
18. How do you configure Azure DevOps to integrate with Azure Monitor?
19. What is the Azure DevOps Audit Log and what does it capture?
20. How do you configure Azure DevOps for multi-tenant access using Azure AD?

---

## Advanced Questions

1. How do you implement a GitOps workflow using Azure DevOps?
2. What is the Azure DevOps pipeline agent pool and how do you manage it?
3. How do you implement pipeline as code with reusable template libraries?
4. What is the difference between `checkout` steps and sparse checkout in Azure DevOps?
5. How do you implement dynamic pipeline generation in Azure DevOps?
6. What is the Azure DevOps Marketplace and how do you create custom extensions?
7. How do you implement pipeline security using YAML pipeline permissions?
8. What is the difference between pipeline-level and stage-level approvals in Azure DevOps?
9. How do you implement cross-project pipeline triggers in Azure DevOps?
10. What is the Azure DevOps pipeline decorator and how is it used?
11. How do you implement pipeline caching to improve build performance?
12. What is the Azure DevOps Environments feature and how does it track deployment history?
13. How do you implement rollback strategies in Azure DevOps release pipelines?
14. What is the Azure DevOps work item integration with pipelines?
15. How do you implement compliance and audit trails in Azure DevOps?

---

## Scenario-Based Questions

1. Your team needs to implement a CI/CD pipeline for a microservices application with 20 services that deploy to AKS. How do you design the pipeline architecture?
2. A production deployment fails and you need to roll back to the previous version immediately. How do you implement automated rollback in Azure DevOps?
3. Your organization needs to enforce that all code changes go through a peer review before merging to main. How do you configure this in Azure DevOps?
4. You need to implement a pipeline that deploys to dev automatically, requires approval for staging, and requires two approvals for production. How do you configure this?
5. Your CI/CD pipeline is taking 45 minutes to complete. How do you analyze and optimize pipeline performance?
6. You need to implement a canary deployment strategy for a critical API service using Azure DevOps. How do you design this?
7. Your organization needs to implement a self-hosted agent pool that scales automatically based on pipeline demand. How do you design this?
8. A security audit requires that all pipeline secrets must be stored in Azure Key Vault and never exposed in logs. How do you implement this?
9. You need to implement a pipeline that builds Docker images, pushes to ACR, and deploys to AKS across three environments. How do you design this?
10. Your team needs to implement feature flag-based deployments using Azure DevOps. How do you design this workflow?

---

## Troubleshooting Questions

1. A pipeline is failing with an authentication error when connecting to Azure. How do you diagnose the service connection issue?
2. A self-hosted agent is not picking up pipeline jobs. How do you diagnose the agent connectivity issue?
3. Pipeline YAML syntax errors are preventing the pipeline from running. How do you validate and fix YAML?
4. A deployment to AKS is failing with a kubectl authentication error. How do you troubleshoot?
5. Pipeline artifacts are not being published correctly. How do you diagnose the issue?
6. A pipeline approval is not sending notifications to the approver. How do you troubleshoot?
7. Pipeline caching is not working as expected, causing slow builds. How do you diagnose?
8. A pipeline is running but not triggering on pull requests. How do you troubleshoot the trigger configuration?
9. Variable group secrets are not being resolved in the pipeline. How do you diagnose?
10. A multi-stage pipeline is not progressing to the next stage despite the previous stage succeeding. How do you troubleshoot?

---

## Production Incident Questions

1. A production deployment pipeline accidentally deploys to the wrong environment. How do you respond and prevent recurrence?
2. A pipeline secret is accidentally exposed in pipeline logs. What is your incident response?
3. A self-hosted agent pool is exhausted, blocking all production deployments. How do you respond?
4. A pipeline deployment causes a production outage and you need to roll back immediately. How do you execute this?
5. Azure DevOps service is experiencing an outage, blocking all CI/CD operations. How do you respond?
6. A malicious pipeline change is detected that could exfiltrate secrets. What is your incident response?
7. A pipeline approval is bypassed due to a misconfigured branch policy. How do you respond?
8. A pipeline deployment causes a database migration failure in production. How do you handle this incident?
9. Azure DevOps agent pool credentials are compromised. What is your incident response?
10. A pipeline change accidentally deletes production Kubernetes resources. How do you respond and recover?

---

## Architecture Design Questions

1. How do you design an Azure DevOps pipeline architecture for a large enterprise with 100+ teams?
2. How do you architect Azure DevOps for a microservices platform with independent deployment cadences?
3. How do you design the Azure DevOps agent pool strategy for a large organization?
4. How do you architect Azure DevOps for compliance with SOC 2 requirements?
5. How do you design the Azure DevOps branching strategy for a platform team?
6. How do you architect Azure DevOps for a multi-cloud deployment strategy?
7. How do you design the Azure DevOps template library for reusable pipeline components?
8. How do you architect Azure DevOps for a GitOps-based deployment model?
9. How do you design the Azure DevOps security model for a multi-tenant organization?
10. How do you architect Azure DevOps for disaster recovery?

---

## Security Questions

1. How do you implement least-privilege access for Azure DevOps service connections?
2. How do you secure Azure DevOps pipelines against secret exposure?
3. How do you implement pipeline approval gates for production deployments?
4. How do you audit Azure DevOps access and pipeline executions?
5. How do you implement branch protection policies in Azure Repos?
6. How do you secure self-hosted Azure DevOps agents?
7. How do you implement RBAC for Azure DevOps projects and pipelines?
8. How do you prevent unauthorized pipeline modifications using YAML pipeline permissions?
9. How do you implement compliance scanning in Azure DevOps pipelines?
10. How do you detect and respond to malicious pipeline activity?

---

## Cost Optimization Questions

1. What are the cost components of Azure DevOps?
2. How do you optimize Azure DevOps costs using self-hosted agents?
3. How do you optimize pipeline execution time to reduce Microsoft-hosted agent costs?
4. What is the cost difference between Microsoft-hosted and self-hosted agents?
5. How do you implement pipeline caching to reduce build times and costs?
6. How do you monitor and alert on Azure DevOps pipeline costs?
7. How do you optimize Azure Artifacts storage costs?
8. How do you right-size Azure DevOps parallel job allocation?
9. What are the cost implications of using Azure DevOps vs GitHub Actions?
10. How do you use Azure Cost Management to track Azure DevOps spending?

---

## Hands-On Practical Questions

1. Write a multi-stage Azure DevOps YAML pipeline for building and deploying a Docker application to AKS.
2. How do you configure a service connection to Azure using a managed identity?
3. Write an Azure DevOps pipeline template for running unit tests and publishing results.
4. How do you configure Azure DevOps to deploy Helm charts to AKS?
5. How do you implement pipeline variable substitution for environment-specific configurations?
6. Write an Azure DevOps pipeline that builds, scans, and pushes a Docker image to ACR.
7. How do you configure Azure DevOps branch policies to require successful builds before merging?
8. How do you implement a pipeline that runs integration tests against a deployed environment?
9. How do you configure Azure DevOps to use a self-hosted agent on AKS?
10. How do you implement pipeline notifications for deployment status?

---

## CI/CD Questions

1. How do you implement trunk-based development with Azure DevOps?
2. What is the difference between continuous integration, continuous delivery, and continuous deployment?
3. How do you implement feature branch deployments in Azure DevOps?
4. How do you implement database migration as part of an Azure DevOps pipeline?
5. How do you implement smoke tests as a deployment gate in Azure DevOps?
6. How do you implement blue-green deployments using Azure DevOps?
7. How do you implement canary releases using Azure DevOps and AKS?
8. How do you implement infrastructure provisioning as part of an Azure DevOps pipeline?
9. How do you implement pipeline-based secret rotation?
10. How do you implement multi-region deployments using Azure DevOps?

---

## Monitoring & Observability Questions

1. How do you integrate Azure DevOps with Azure Monitor for pipeline monitoring?
2. How do you implement deployment tracking in Azure Monitor using Azure DevOps?
3. How do you configure Azure DevOps to send deployment events to Application Insights?
4. How do you monitor Azure DevOps agent pool health?
5. How do you implement pipeline performance monitoring in Azure DevOps?
6. How do you track deployment frequency and lead time using Azure DevOps metrics?
7. How do you implement DORA metrics tracking using Azure DevOps?
8. How do you configure Azure DevOps to alert on pipeline failures?
9. How do you implement deployment audit trails in Azure DevOps?
10. How do you monitor Azure DevOps service health and plan for outages?

---

## Terraform/IaC Questions

1. How do you manage Azure DevOps projects and pipelines using Terraform?
2. How do you configure Azure DevOps service connections using Terraform?
3. How do you manage Azure DevOps variable groups using Terraform?
4. How do you configure Azure DevOps agent pools using Terraform?
5. How do you manage Azure DevOps branch policies using Terraform?
