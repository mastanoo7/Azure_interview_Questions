# GitHub Actions Interview Questions

---

## Beginner Questions

1. What is GitHub Actions and what is its primary purpose?
2. What is a GitHub Actions workflow and how is it structured?
3. What is a GitHub Actions job and how does it relate to a workflow?
4. What is a GitHub Actions step and what types of steps are available?
5. What is a GitHub Actions action and how is it different from a step?
6. What is a GitHub Actions runner and what types are available?
7. What is the difference between GitHub-hosted runners and self-hosted runners?
8. What is a workflow trigger in GitHub Actions?
9. What is the `on` keyword in a GitHub Actions workflow?
10. What is the difference between `push` and `pull_request` triggers?
11. What is a GitHub Actions secret and how is it used?
12. What is the difference between repository secrets and environment secrets?
13. What is a GitHub Actions environment and how is it used?
14. What is the `GITHUB_TOKEN` and what permissions does it have?
15. What is a GitHub Actions artifact and how is it used?
16. What is the `actions/checkout` action used for?
17. What is the `actions/setup-node` action used for?
18. What is a GitHub Actions matrix strategy?
19. What is the `needs` keyword in GitHub Actions?
20. What is the difference between `runs-on` and `container` in a GitHub Actions job?

---

## Intermediate Questions

1. How do you implement reusable workflows in GitHub Actions?
2. What is the difference between reusable workflows and composite actions?
3. How do you implement workflow dispatch with input parameters?
4. How do you configure GitHub Actions to deploy to Azure using OIDC?
5. What is the `azure/login` action and how does it work with OIDC?
6. How do you implement environment protection rules in GitHub Actions?
7. How do you configure required reviewers for a GitHub Actions environment?
8. How do you implement conditional steps in GitHub Actions?
9. What is the `if` expression syntax in GitHub Actions?
10. How do you implement GitHub Actions caching for dependencies?
11. How do you configure GitHub Actions to build and push Docker images to ACR?
12. How do you implement GitHub Actions for AKS deployments?
13. What is the difference between `github.event` and `github.context` in GitHub Actions?
14. How do you implement GitHub Actions for Terraform deployments?
15. How do you configure GitHub Actions to run on a schedule?
16. What is the `concurrency` keyword in GitHub Actions and when would you use it?
17. How do you implement GitHub Actions for multi-environment deployments?
18. How do you configure GitHub Actions to use Azure Key Vault secrets?
19. What is the GitHub Actions `permissions` keyword and how is it used?
20. How do you implement GitHub Actions for container image scanning?

---

## Advanced Questions

1. How does GitHub Actions OIDC work for keyless authentication to Azure?
2. What is the GitHub Actions runner architecture and how does it execute jobs?
3. How do you implement GitHub Actions for a GitOps workflow with Flux or ArgoCD?
4. What is the GitHub Actions `workflow_call` event and how is it used?
5. How do you implement GitHub Actions for dynamic matrix generation?
6. What is the GitHub Actions expressions syntax and how do you use it for complex conditions?
7. How do you implement GitHub Actions for parallel deployments across multiple regions?
8. What is the GitHub Actions `environment` protection rule and how does it implement deployment gates?
9. How do you implement GitHub Actions for infrastructure drift detection?
10. What is the GitHub Actions large runner feature and when would you use it?
11. How do you implement GitHub Actions for compliance scanning and policy enforcement?
12. What is the GitHub Actions `actions/github-script` action and how is it used?
13. How do you implement GitHub Actions for automated dependency updates?
14. What is the GitHub Advanced Security integration with GitHub Actions?
15. How do you implement GitHub Actions for multi-cloud deployments?

---

## Scenario-Based Questions

1. Your team needs to implement a CI/CD pipeline that builds a Docker image, scans it for vulnerabilities, pushes to ACR, and deploys to AKS. How do you design this GitHub Actions workflow?
2. You need to implement a GitHub Actions workflow that deploys to dev automatically but requires approval for production. How do you configure this?
3. A GitHub Actions workflow is taking 30 minutes to complete. How do you analyze and optimize it?
4. You need to implement a GitHub Actions workflow that runs Terraform plan on pull requests and applies on merge to main. How do you design this?
5. Your organization needs to implement GitHub Actions OIDC authentication to Azure without storing credentials as secrets. How do you configure this?
6. You need to implement a GitHub Actions workflow that deploys to multiple Azure regions in parallel. How do you design this?
7. A security audit requires that all GitHub Actions workflows must use pinned action versions. How do you enforce this?
8. You need to implement a GitHub Actions workflow that automatically rolls back a deployment if health checks fail. How do you design this?
9. Your team needs to implement a reusable GitHub Actions workflow library for all microservices. How do you design this?
10. You need to implement GitHub Actions for a monorepo where each service has independent deployment pipelines. How do you design this?

---

## Troubleshooting Questions

1. A GitHub Actions workflow is failing with an authentication error when connecting to Azure. How do you diagnose?
2. GitHub Actions OIDC authentication is failing with a token validation error. How do you troubleshoot?
3. A self-hosted runner is not picking up GitHub Actions jobs. How do you diagnose the connectivity issue?
4. GitHub Actions cache is not being restored correctly. How do you troubleshoot?
5. A GitHub Actions deployment to AKS is failing with a kubectl error. How do you diagnose?
6. GitHub Actions environment protection rules are not triggering approval requests. How do you troubleshoot?
7. A GitHub Actions matrix job is failing for specific combinations. How do you diagnose?
8. GitHub Actions secrets are not being resolved in the workflow. How do you troubleshoot?
9. A reusable workflow is not receiving inputs correctly. How do you diagnose?
10. GitHub Actions workflow is not triggering on the expected events. How do you troubleshoot?

---

## Production Incident Questions

1. A GitHub Actions workflow accidentally deploys to production without approval due to a misconfigured environment. How do you respond?
2. A GitHub Actions secret is accidentally exposed in workflow logs. What is your incident response?
3. A self-hosted runner pool is exhausted, blocking all production deployments. How do you respond?
4. A GitHub Actions deployment causes a production outage and you need to roll back immediately. How do you execute this?
5. GitHub Actions service is experiencing an outage, blocking all CI/CD operations. How do you respond?
6. A malicious GitHub Actions workflow is detected that could exfiltrate secrets. What is your incident response?
7. A GitHub Actions workflow change accidentally deletes production Kubernetes resources. How do you respond?
8. GitHub Actions OIDC federated credentials expire, blocking all Azure deployments. How do you recover?
9. A GitHub Actions workflow triggers a runaway loop causing excessive billing. How do you respond?
10. A supply chain attack compromises a third-party GitHub Action used in your workflows. What is your incident response?

---

## Architecture Design Questions

1. How do you design a GitHub Actions workflow architecture for a large enterprise with 100+ repositories?
2. How do you architect GitHub Actions for a microservices platform with independent deployment cadences?
3. How do you design the GitHub Actions runner strategy for a large organization?
4. How do you architect GitHub Actions for compliance with SOC 2 requirements?
5. How do you design the GitHub Actions reusable workflow library for an enterprise?
6. How do you architect GitHub Actions for a multi-cloud deployment strategy?
7. How do you design GitHub Actions security controls for a regulated industry?
8. How do you architect GitHub Actions for a GitOps-based deployment model?
9. How do you design the GitHub Actions secret management strategy for an enterprise?
10. How do you architect GitHub Actions for disaster recovery?

---

## Security Questions

1. How do you implement least-privilege permissions for GitHub Actions workflows?
2. How do you implement OIDC for keyless authentication to Azure from GitHub Actions?
3. How do you prevent secret exposure in GitHub Actions workflow logs?
4. How do you implement branch protection rules to secure GitHub Actions deployments?
5. How do you audit GitHub Actions workflow executions for compliance?
6. How do you secure self-hosted GitHub Actions runners?
7. How do you implement supply chain security for GitHub Actions using pinned versions?
8. How do you implement GitHub Advanced Security scanning in GitHub Actions?
9. How do you prevent unauthorized workflow modifications using CODEOWNERS?
10. How do you detect and respond to malicious GitHub Actions activity?

---

## Cost Optimization Questions

1. What are the cost components of GitHub Actions?
2. How do you optimize GitHub Actions costs using self-hosted runners?
3. How do you optimize workflow execution time to reduce GitHub-hosted runner costs?
4. What is the cost difference between GitHub-hosted and self-hosted runners?
5. How do you implement workflow caching to reduce build times and costs?
6. How do you monitor and alert on GitHub Actions usage costs?
7. How do you optimize GitHub Actions costs for a large organization?
8. How do you right-size GitHub Actions runner allocation?
9. What are the cost implications of using GitHub Actions vs Azure DevOps?
10. How do you implement GitHub Actions cost governance for multiple teams?

---

## Hands-On Practical Questions

1. Write a GitHub Actions workflow that builds a Docker image and pushes it to ACR using OIDC.
2. How do you configure GitHub Actions OIDC federated credentials for Azure?
3. Write a GitHub Actions workflow that deploys a Helm chart to AKS.
4. How do you implement a reusable GitHub Actions workflow for Terraform deployments?
5. Write a GitHub Actions workflow that runs on pull requests and performs security scanning.
6. How do you configure a GitHub Actions self-hosted runner on AKS?
7. Write a GitHub Actions workflow with matrix strategy for multi-environment deployments.
8. How do you implement GitHub Actions caching for Docker layer caching?
9. Write a GitHub Actions workflow that implements a canary deployment to AKS.
10. How do you configure GitHub Actions to automatically create a GitHub release on tag push?

---

## CI/CD Questions

1. How do you implement trunk-based development with GitHub Actions?
2. How do you implement feature branch deployments using GitHub Actions?
3. How do you implement database migrations as part of a GitHub Actions pipeline?
4. How do you implement smoke tests as a deployment gate in GitHub Actions?
5. How do you implement blue-green deployments using GitHub Actions and AKS?
6. How do you implement canary releases using GitHub Actions?
7. How do you implement infrastructure provisioning as part of a GitHub Actions pipeline?
8. How do you implement multi-region deployments using GitHub Actions?
9. How do you implement automated rollback in a GitHub Actions deployment workflow?
10. How do you implement GitOps with GitHub Actions and Flux?

---

## Monitoring & Observability Questions

1. How do you integrate GitHub Actions with Azure Monitor for deployment tracking?
2. How do you implement deployment notifications using GitHub Actions?
3. How do you track DORA metrics using GitHub Actions?
4. How do you monitor GitHub Actions runner health?
5. How do you implement pipeline performance monitoring for GitHub Actions?
6. How do you configure GitHub Actions to send deployment events to Application Insights?
7. How do you implement deployment audit trails using GitHub Actions?
8. How do you monitor GitHub Actions workflow failure rates?
9. How do you implement GitHub Actions status checks for pull requests?
10. How do you monitor GitHub Actions self-hosted runner utilization?

---

## Terraform/IaC Questions

1. How do you implement a GitHub Actions workflow for Terraform plan and apply?
2. How do you manage Terraform state in GitHub Actions using Azure Storage?
3. How do you implement Terraform drift detection using GitHub Actions?
4. How do you configure GitHub Actions for Terraform workspace management?
5. How do you implement Terraform module testing using GitHub Actions?
