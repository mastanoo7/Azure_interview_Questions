# Azure Container Registry (ACR) Interview Questions

---

## Beginner Questions

1. What is Azure Container Registry (ACR) and what problem does it solve?
2. What are the three service tiers of ACR and how do they differ?
3. What is a container image and how is it stored in ACR?
4. What is a repository in ACR and how does it differ from a registry?
5. How do you push a Docker image to ACR using the Docker CLI?
6. How do you pull an image from ACR in a Kubernetes deployment?
7. What is the ACR login server URL format?
8. What authentication methods does ACR support?
9. What is an ACR admin account and when should it be used?
10. What is the difference between ACR Basic, Standard, and Premium tiers?
11. How do you list all repositories in an ACR instance using Azure CLI?
12. What is an image tag and how is it used in ACR?
13. What is a manifest in the context of ACR?
14. How do you delete an image from ACR?
15. What is ACR Tasks and what is its primary use case?
16. What is the difference between a Docker image and an OCI artifact?
17. How do you authenticate to ACR from an AKS cluster?
18. What is geo-replication in ACR and which tier supports it?
19. What is a webhook in ACR and how is it used?
20. How do you enable the admin user on an ACR instance?

---

## Intermediate Questions

1. How does ACR integrate with Azure Active Directory for authentication?
2. What is a service principal and how is it used to authenticate to ACR?
3. How do you configure ACR to use a managed identity for authentication?
4. What is ACR Tasks and how do you create a multi-step task?
5. How do you configure automated image builds triggered by a Git commit in ACR Tasks?
6. What is the ACR build cache and how does it improve build performance?
7. How do you configure geo-replication in ACR and what are the benefits?
8. What is content trust in ACR and how does it work?
9. How do you configure a private endpoint for ACR?
10. What is the ACR quarantine feature and how is it used in a secure pipeline?
11. How do you configure image retention policies in ACR?
12. What is the difference between `az acr import` and `docker push` for populating ACR?
13. How do you configure ACR to scan images for vulnerabilities using Microsoft Defender?
14. What is a connected registry and when would you use it?
15. How do you configure ACR replication policies and failover behavior?
16. What is the ACR token-based authentication model?
17. How do you configure scope maps in ACR for fine-grained access control?
18. How does ACR handle multi-architecture images?
19. What is the OCI Distribution Specification and how does ACR support it?
20. How do you configure ACR to store Helm charts?

---

## Advanced Questions

1. How does ACR handle image layer deduplication and what are the storage implications?
2. What is the ACR dedicated data endpoint and why is it important for firewall configurations?
3. How does ACR implement content addressable storage?
4. What is the difference between ACR replication and ACR import for cross-region image availability?
5. How do you implement a zero-downtime image promotion pipeline using ACR?
6. What are the ACR rate limits and how do they impact large-scale Kubernetes deployments?
7. How does ACR handle concurrent push operations and what are the consistency guarantees?
8. What is the ACR agent pool feature and when would you use it?
9. How do you implement image signing and verification using Notary v2 with ACR?
10. What is the difference between ACR Tasks base image updates and scheduled tasks?
11. How does ACR handle large images and what are the performance considerations?
12. What is the ACR cache rule feature and how does it work for upstream registry proxying?
13. How do you implement a multi-stage build pipeline using ACR Tasks?
14. What are the network bandwidth implications of ACR geo-replication?
15. How does ACR integrate with Azure Policy for compliance enforcement?

---

## Scenario-Based Questions

1. Your AKS cluster is pulling images from ACR and experiencing high latency due to cross-region traffic. How do you resolve this?
2. A security scan reveals a critical CVE in a base image used by 50 microservices. How do you remediate this at scale using ACR?
3. Your CI/CD pipeline needs to build and push images to ACR without storing credentials in the pipeline. How do you implement this?
4. You need to mirror images from Docker Hub to ACR to avoid rate limiting in your AKS cluster. How do you implement this?
5. A developer accidentally pushed an image with hardcoded secrets to ACR. What is your incident response?
6. Your organization requires all container images to be signed before deployment to production AKS. How do you implement this?
7. You need to implement a multi-region ACR setup where each region has a local copy of all images. How do you architect this?
8. Your ACR is running out of storage due to untagged images accumulating over time. How do you implement automated cleanup?
9. A compliance requirement mandates that all container images must be scanned and approved before being deployed to production. How do you implement this gate?
10. You need to implement a connected registry for an air-gapped environment that occasionally syncs with the cloud ACR. How do you set this up?

---

## Troubleshooting Questions

1. An AKS pod fails with `ImagePullBackOff` when pulling from ACR. What are the possible causes and how do you diagnose them?
2. ACR Tasks builds are failing intermittently. How do you investigate the root cause?
3. Image pulls from ACR are slow despite geo-replication being enabled. How do you diagnose this?
4. A `docker push` to ACR fails with a 401 Unauthorized error. What are the possible causes?
5. ACR geo-replication shows a replication in a failed state. How do you troubleshoot and recover?
6. Image vulnerability scanning in ACR is not triggering. How do you diagnose this?
7. ACR webhooks are not firing after image pushes. How do you troubleshoot?
8. A private endpoint for ACR is configured but DNS resolution is failing. How do you diagnose?
9. ACR Tasks are timing out during large image builds. How do you investigate and resolve?
10. Content trust verification is failing for images that were previously signed. How do you troubleshoot?

---

## Production Incident Questions

1. Your production AKS cluster cannot pull images from ACR due to an expired service principal credential. How do you respond?
2. ACR geo-replication fails during a regional outage, causing image pull failures in a secondary region. What is your response?
3. A malicious image is discovered in ACR that has already been deployed to production AKS. What is your incident response?
4. ACR storage quota is exhausted, blocking all CI/CD pipelines from pushing new images. How do you respond?
5. A network security group change blocks ACR access from AKS, causing all pod restarts to fail. How do you recover?
6. ACR admin credentials are leaked in a public repository. What is your immediate response?
7. A base image update in ACR Tasks triggers a rebuild that breaks 20 production services simultaneously. How do you handle this?
8. ACR private endpoint DNS resolution breaks after a VNet DNS configuration change. How do you recover?
9. ACR rate limiting causes widespread image pull failures across your AKS fleet. How do you respond?
10. A corrupted image layer in ACR causes intermittent pod startup failures. How do you diagnose and remediate?

---

## Architecture Design Questions

1. How do you design an ACR architecture for a global enterprise with teams in multiple regions?
2. How do you design an image promotion pipeline from development to production using ACR?
3. How do you architect ACR for a zero-trust security model?
4. How do you design ACR integration for an air-gapped or disconnected environment?
5. How do you architect ACR to support a multi-tenant platform where each tenant has isolated image repositories?
6. How do you design a disaster recovery strategy for ACR?
7. How do you architect ACR for compliance with SOC 2 and ISO 27001 requirements?
8. How do you design the ACR network architecture for private connectivity from AKS?
9. How do you architect ACR Tasks for a large-scale automated build system?
10. How do you design ACR integration with a third-party vulnerability scanning solution?

---

## Security Questions

1. How do you implement least-privilege access to ACR using Azure RBAC?
2. What ACR roles are available and what permissions does each grant?
3. How do you disable public network access to ACR and enforce private connectivity?
4. How do you implement image signing and verification in ACR?
5. How do you configure ACR to integrate with Microsoft Defender for Containers?
6. What is the ACR quarantine policy and how does it prevent unscanned images from being deployed?
7. How do you audit ACR access and operations using Azure Monitor?
8. How do you implement network access restrictions for ACR using service endpoints vs private endpoints?
9. How do you rotate ACR credentials and tokens without causing service disruption?
10. How do you prevent the use of the ACR admin account in a production environment?

---

## Cost Optimization Questions

1. How do you implement image retention policies to reduce ACR storage costs?
2. What is the cost difference between ACR Basic, Standard, and Premium tiers?
3. How do you optimize ACR costs for a multi-region deployment?
4. How do you reduce ACR data transfer costs for AKS image pulls?
5. How do you monitor and alert on ACR storage consumption?
6. What is the cost impact of enabling geo-replication in ACR?
7. How do you implement automated cleanup of untagged and unused images in ACR?
8. How do you use ACR cache rules to reduce upstream registry egress costs?
9. What are the cost implications of using ACR Tasks vs external CI/CD for image builds?
10. How do you right-size ACR tier selection based on actual usage patterns?

---

## Hands-On Practical Questions

1. Write the Azure CLI command to create an ACR instance with geo-replication enabled in two regions.
2. How do you configure an AKS cluster to use ACR without storing credentials using managed identity?
3. Write an ACR Tasks YAML definition for a multi-step build, test, and push pipeline.
4. How do you import an image from Docker Hub to ACR using Azure CLI?
5. Write the Azure CLI command to list all images in ACR with their sizes and last push dates.
6. How do you configure a webhook in ACR to trigger an Azure Function on image push?
7. How do you purge untagged images older than 30 days from ACR using ACR Tasks?
8. Write the command to log in to ACR using a managed identity from an Azure VM.
9. How do you configure scope maps and tokens for read-only access to a specific repository in ACR?
10. How do you enable vulnerability scanning for all images in ACR using Azure CLI?

---

## CI/CD Questions

1. How do you integrate ACR into an Azure DevOps pipeline for building and pushing images?
2. How do you use GitHub Actions to build and push images to ACR?
3. How do you implement image tagging strategies in a CI/CD pipeline using ACR?
4. How do you implement a promotion workflow where images move from dev to staging to prod ACR repositories?
5. How do you use ACR Tasks to trigger downstream pipeline stages after an image push?
6. How do you implement image vulnerability scanning as a quality gate in a CI/CD pipeline?
7. How do you handle ACR authentication in a GitHub Actions workflow using OIDC?
8. How do you implement parallel image builds for multiple services using ACR Tasks?
9. How do you implement rollback in a CI/CD pipeline using ACR image tags?
10. How do you configure ACR to automatically rebuild images when a base image is updated?

---

## Monitoring & Observability Questions

1. What metrics does ACR expose through Azure Monitor?
2. How do you create alerts for ACR storage quota approaching limits?
3. How do you monitor ACR image pull latency across regions?
4. How do you use Azure Monitor to track ACR authentication failures?
5. How do you monitor ACR Tasks execution and alert on failures?
6. What diagnostic logs are available for ACR and how do you enable them?
7. How do you monitor ACR geo-replication health and lag?
8. How do you track image push and pull activity in ACR for audit purposes?
9. How do you set up a dashboard in Azure Monitor for ACR operational metrics?
10. How do you monitor ACR vulnerability scan results and alert on critical findings?

---

## Terraform/IaC Questions

1. How do you provision an ACR instance with geo-replication using Terraform?
2. How do you configure ACR RBAC role assignments using Terraform?
3. How do you manage ACR private endpoints and DNS configuration using Terraform?
4. How do you configure ACR retention policies and webhooks using Terraform?
5. How do you handle ACR admin credentials securely in Terraform state?
