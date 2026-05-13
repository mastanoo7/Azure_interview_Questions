# 🚀 Azure DevOps & AKS — Real-Time & Scenario-Based Interview Questions

> **Level:** Mid to Senior | **Format:** Scenario-Based, Real-Time, Hands-On  
> **Topics Covered:** Azure DevOps (Pipelines, Repos, Boards, Artifacts) | Azure Kubernetes Service (AKS)

---

## 📋 Table of Contents

- [Part 1: Azure DevOps — Interview Questions](#part-1-azure-devops)
- [Part 2: Azure Kubernetes Service (AKS) — Interview Questions](#part-2-azure-kubernetes-service-aks)
- [Bonus: Cross-Topic Scenario Questions](#bonus-cross-topic-scenario-questions)

---

# Part 1: Azure DevOps

---

### Q1. 🔴 Scenario: Pipeline Fails on Production Deployment

**Your Azure DevOps release pipeline deploys successfully to `Dev` and `QA` environments but consistently fails at `Production`. Logs show a `403 Forbidden` error when accessing Azure Key Vault. How do you troubleshoot and fix this?**

**Expected Answer:**
- Check the **Service Connection** used in the Production stage — it may be pointing to a different Service Principal than Dev/QA.
- Verify that the **Managed Identity or Service Principal** has `Key Vault Secrets User` or `Key Vault Reader` RBAC role assigned on the Production Key Vault.
- Confirm the Key Vault's **Access Policies** or **RBAC** mode is configured correctly for the production subscription.
- Check if the Production stage is using a **different agent pool** (self-hosted vs Microsoft-hosted) where network access to Key Vault may be restricted via Private Endpoints.
- Resolution: Assign correct RBAC, configure Private Endpoint DNS, or add the agent's IP to Key Vault firewall.

---

### Q2. 🔴 Scenario: Parallel Jobs and Cost Optimization

**You have 10 microservices, each with its own pipeline. All pipelines trigger simultaneously on a merge to `main`. Your team complains about long queue times. How do you optimize this in Azure DevOps?**

**Expected Answer:**
- Increase the number of **parallel jobs** in the Organization settings (purchase more if needed).
- Use **self-hosted agent pools** to eliminate queue times for internal builds.
- Implement **path filters** in pipeline triggers so only the affected microservice pipeline runs on a given change.
- Use **pipeline templates** and a **monorepo strategy** with `changes` detection using `git diff`.
- Implement **caching** (NuGet, npm, Maven) using the `Cache` task to reduce build time per job.

---

### Q3. 🔴 Scenario: Blue-Green Deployment Strategy

**Your team wants to implement a Blue-Green deployment strategy using Azure DevOps pipelines and Azure App Service. How would you design this pipeline?**

**Expected Answer:**
- Azure App Service has **deployment slots** (e.g., `production` and `staging`).
- Pipeline stages:
  1. **Build** → produce artifact
  2. **Deploy to Staging Slot** → deploy app to the `staging` slot
  3. **Run Smoke Tests** → validate the staging slot endpoint
  4. **Approval Gate** → manual or automated approval
  5. **Slot Swap** → use `AzureAppServiceManage@0` task with `SwapWithProduction`
  6. **Monitor** → post-swap health checks; if failed, swap back immediately.
- Use **release gates** with Azure Monitor alerts or App Insights availability tests before slot swap.

---

### Q4. 🟡 Scenario: Secret Management in Pipelines

**A junior developer hardcoded an API key in the `azure-pipelines.yml` file and pushed it to Azure Repos. What immediate actions do you take, and how do you prevent this in the future?**

**Expected Answer:**
- **Immediate Actions:**
  - Rotate/revoke the exposed API key immediately.
  - Use `git filter-branch` or **BFG Repo Cleaner** to purge the secret from git history.
  - Audit access logs to check if the secret was misused.
- **Prevention:**
  - Store secrets in **Azure Key Vault** and reference them as pipeline variables using the `AzureKeyVault@2` task.
  - Use **Variable Groups** linked to Key Vault in Azure DevOps Library.
  - Enforce **branch policies** with a pre-receive hook or **git-secrets** scanning tool.
  - Enable **Microsoft Defender for DevOps** for secret scanning on push.

---

### Q5. 🔴 Scenario: Multi-Stage YAML Pipeline Design

**Design a multi-stage YAML pipeline for a Node.js application with the following requirements: Unit tests → Code coverage → Docker build → Push to ACR → Deploy to AKS.**

**Expected Answer:**
```yaml
trigger:
  branches:
    include: [ main ]

variables:
  acrName: 'myacr.azurecr.io'
  imageName: 'myapp'
  k8sNamespace: 'production'

stages:

- stage: Test
  jobs:
  - job: UnitTest
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '18.x'
    - script: npm ci && npm test -- --coverage
      displayName: 'Run Unit Tests'
    - task: PublishCodeCoverageResults@1
      inputs:
        codeCoverageTool: 'Cobertura'
        summaryFileLocation: 'coverage/cobertura-coverage.xml'

- stage: Build
  dependsOn: Test
  jobs:
  - job: DockerBuild
    steps:
    - task: Docker@2
      inputs:
        command: 'buildAndPush'
        containerRegistry: 'ACR-ServiceConnection'
        repository: '$(imageName)'
        tags: '$(Build.BuildId)'

- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: DeployAKS
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@0
            inputs:
              action: 'deploy'
              kubernetesServiceConnection: 'AKS-ServiceConnection'
              namespace: '$(k8sNamespace)'
              manifests: 'k8s/*.yaml'
              containers: '$(acrName)/$(imageName):$(Build.BuildId)'
```

---

### Q6. 🟡 Scenario: Branch Policies and Pull Request Governance

**Your team merges broken code to `main` frequently. As a DevOps engineer, how do you enforce code quality gates using Azure DevOps?**

**Expected Answer:**
- Enable **Branch Policies** on `main`:
  - Require minimum number of **reviewers** (e.g., 2)
  - Require linked **work items**
  - Require **build validation** — run the CI pipeline as a PR check
  - Enable **comment resolution** policy
  - Enable **Merge strategy** (Squash merge or Rebase)
- Add **Status Checks** from SonarQube or Snyk integrated as pipeline tasks.
- Use **CODEOWNERS** file to auto-assign reviewers based on file paths.
- Enable **Gated Check-in** — block direct pushes to protected branches.

---

### Q7. 🔴 Scenario: Pipeline Performance Degradation

**Your build pipeline that used to take 8 minutes now takes 25 minutes. No code changes were made to the pipeline. What do you investigate?**

**Expected Answer:**
- Check **agent availability** — all agents may be busy causing queue time.
- Review **pipeline analytics** in Azure DevOps for stage-by-stage duration comparison.
- Check if **NuGet/npm cache** was invalidated — a dependency change could cause full re-download.
- Investigate **external dependencies** — NuGet feed, npm registry, or test services being slow.
- Check **Docker layer caching** — if base image changed, full rebuild occurs.
- Review **test parallelism** — tests running sequentially instead of in parallel.
- Check if a new **SonarQube analysis** or **security scan** stage was added silently.

---

### Q8. 🟡 Scenario: Artifact Management and Versioning

**Your team consumes internal NuGet packages from Azure Artifacts. After a breaking change in a shared library, 5 downstream services broke in production. How do you prevent this?**

**Expected Answer:**
- Implement **Semantic Versioning** (SemVer) — breaking changes must increment the major version.
- Use **upstream sources** and configure **retention policies** to prevent accidental deletion of stable versions.
- Enable **package deprecation** instead of deletion for old versions.
- Implement **version pinning** in downstream services — don't use wildcard versions (`*`).
- Use **Azure Artifacts views** — promote packages through `@prerelease → @release` views; downstream services consume only `@release`.
- Add **automated compatibility tests** in CI that test against the latest package version before merging.

---

### Q9. 🔴 Scenario: Environment-Specific Configuration

**You manage 4 environments: Dev, QA, Staging, Production. Each has different connection strings, feature flags, and API endpoints. How do you manage this in Azure DevOps pipelines without duplicating code?**

**Expected Answer:**
- Use **Variable Groups** per environment in Azure DevOps Library.
- Link Variable Groups to **Azure Key Vault** for sensitive values.
- Reference variable groups in YAML pipelines:
  ```yaml
  variables:
  - group: 'VG-Production'
  ```
- Use **environment-scoped variables** at the stage level:
  ```yaml
  stages:
  - stage: Production
    variables:
    - group: 'VG-Production'
  ```
- For feature flags, integrate **Azure App Configuration** with environment-specific labels.
- Use **tokenization** — replace `__TOKEN__` placeholders in config files during deployment using `FileTransform` or `ReplaceTokens` tasks.

---

### Q10. 🟡 Scenario: Rolling Back a Failed Release

**A deployment to production breaks a critical API. You need to roll back within 5 minutes. What is your rollback strategy using Azure DevOps?**

**Expected Answer:**
- **Pre-configured rollback strategy:**
  - Keep the previous deployment artifact version tagged in ACR.
  - Use **Release pipeline with Rollback stage** that re-deploys the last known good artifact.
- **Immediate steps:**
  1. Trigger the rollback stage manually or via a release gate failure.
  2. For App Services: Swap deployment slot back to previous version.
  3. For AKS: Run `kubectl rollout undo deployment/<name>` or re-trigger pipeline with previous image tag.
- **Preventive measure:** Store the last successful `Build.BuildId` as a pipeline variable or in Azure Table Storage for quick retrieval.
- Enable **Deployment history** in Azure DevOps Environments to audit and re-deploy previous versions.

---

### Q11. 🔴 Scenario: Service Connection Security

**During a security audit, you find that multiple pipelines share a single Azure Service Connection with Contributor access at the subscription level. How do you remediate this?**

**Expected Answer:**
- Apply **Principle of Least Privilege**:
  - Scope Service Connections to **Resource Group** level, not subscription.
  - Assign only required roles (e.g., `AKS Cluster User`, `ACR Push`).
- Create **separate Service Connections per environment** (Dev, QA, Prod).
- Enable **Service Connection security** — restrict which pipelines can use each connection.
- Use **Workload Identity Federation** (OIDC) instead of secret-based Service Principals to eliminate credential rotation.
- Audit Service Principal permissions using **Azure AD Access Reviews**.

---

### Q12. 🟡 Scenario: Test Result Reporting and Flaky Tests

**Your pipeline has 500 unit tests. 20 of them fail intermittently, blocking deployments multiple times per week. How do you address flaky tests in Azure DevOps?**

**Expected Answer:**
- Use **Azure DevOps Test Analytics** → Flaky Tests report to identify patterns.
- Mark flaky tests with a `[Flaky]` attribute or custom category and configure pipeline to **quarantine** them (run but don't fail the build).
- Use `rerunFailedTests: true` in the `VSTest` or `DotNetCoreCLI` task to auto-retry flaky tests up to 3 times.
- Create a **tech debt work item** tracked on Azure Boards for each confirmed flaky test.
- Set up a **separate nightly pipeline** to run flaky tests in isolation with detailed logging.

---

### Q13. 🔴 Scenario: Compliance and Audit Trail

**Your organization must comply with SOC 2. Auditors require proof that no code goes to production without approval and all deployments are logged. How do you implement this in Azure DevOps?**

**Expected Answer:**
- Enable **Approval Gates** on Production environment in Azure DevOps with designated approvers.
- Use **Deployment history** in Environments — each deployment is logged with who approved, who triggered, and which artifact was deployed.
- Enable **Audit Logs** at the Organization level (Organization Settings → Audit).
- Stream audit logs to **Azure Monitor / Log Analytics** for long-term retention.
- Enforce **Branch Policies** to ensure PR-based workflow with reviewer sign-off.
- Integrate with **Azure Policy** to enforce compliant deployments.
- Use **YAML pipelines stored in Repos** — any pipeline change requires a PR (immutable audit trail).

---

### Q14. 🟡 Scenario: Monorepo Pipeline Strategy

**Your company moves from polyrepo to monorepo. You have 8 services in one repo. How do you set up pipelines so only the affected service is built and deployed on each commit?**

**Expected Answer:**
- Use **path filters** in YAML pipeline triggers:
  ```yaml
  trigger:
    paths:
      include:
      - services/order-service/**
  ```
- Create **one pipeline per service**, each with its own path filter.
- For a more dynamic approach, use a **meta-pipeline** that:
  1. Detects changed paths using `git diff --name-only HEAD~1`
  2. Dynamically triggers child pipelines using `az pipelines run` or REST API.
- Use **Azure DevOps Pipeline Resources** to chain pipelines with `trigger` on upstream pipelines.

---

### Q15. 🔴 Scenario: Disaster Recovery for Azure DevOps

**Your Azure DevOps organization becomes unavailable during a critical release. What DR strategies do you have in place?**

**Expected Answer:**
- **Repository mirroring:** Use `git mirror` to replicate repos to GitHub or Azure secondary region.
- **Pipeline as Code:** All pipelines are YAML stored in repos — they can be recreated in another DevOps org.
- **Artifact backup:** ACR images and NuGet packages are geo-replicated.
- **Run pipelines from GitHub Actions** as a fallback using the same YAML with minor modifications.
- Maintain **offline runbooks** with manual deployment steps for emergency use.
- Use **Azure DevOps REST API** to periodically export project metadata, dashboards, and work item data.
- Test DR quarterly with a **failover drill**.

---

---

# Part 2: Azure Kubernetes Service (AKS)

---

### Q1. 🔴 Scenario: Pod CrashLoopBackOff

**A critical payment service pod in AKS keeps going into `CrashLoopBackOff`. The application was working fine yesterday. How do you diagnose and fix it?**

**Expected Answer:**
- **Immediate diagnosis:**
  ```bash
  kubectl get pods -n payments
  kubectl describe pod <pod-name> -n payments   # Check Events section
  kubectl logs <pod-name> -n payments --previous  # Logs from crashed container
  ```
- **Common causes to check:**
  - Application error on startup (missing env variable, failed DB connection)
  - OOMKilled — pod exceeding memory limit → check `kubectl describe pod` for `OOMKilled` reason
  - Liveness probe misconfigured — killing healthy pod
  - Image pull failure or wrong image tag
  - Missing ConfigMap or Secret the container depends on
- **Resolution:**
  - Fix the root cause in application config or resource limits
  - Increase memory limit if OOMKilled
  - Temporarily add `sleep 3600` as command to debug inside container interactively

---

### Q2. 🔴 Scenario: AKS Node Pool Scaling Issue

**During a flash sale, your e-commerce app on AKS can't scale fast enough. Pods are in `Pending` state for 10+ minutes. What is your short-term and long-term fix?**

**Expected Answer:**
- **Short-term (immediate):**
  - Check node capacity: `kubectl describe nodes | grep -A5 Conditions`
  - Manually scale node pool: `az aks nodepool scale --cluster-name ... --node-count 10`
  - Increase Cluster Autoscaler max nodes temporarily.
- **Long-term:**
  - Enable **Cluster Autoscaler** with appropriate min/max node counts.
  - Configure **Horizontal Pod Autoscaler (HPA)** based on CPU/memory or custom metrics (via KEDA).
  - Enable **Virtual Nodes (ACI burst)** — pending pods overflow to Azure Container Instances instantly.
  - Pre-warm nodes before events using a **scheduled scale-up CronJob**.
  - Use **Priority Classes** to ensure critical pods are scheduled first.

---

### Q3. 🔴 Scenario: Zero-Downtime Deployment in AKS

**You need to deploy a new version of your API (v2) in AKS without any downtime. Traffic must gradually shift from v1 to v2. How do you achieve this?**

**Expected Answer:**
- Use **Canary Deployment** strategy:
  - Deploy v2 with 1 replica alongside v1's 9 replicas.
  - Both deployments share the same Service label selector.
  - Traffic splits ~10% to v2 naturally.
  - Monitor error rates via Azure Monitor / Prometheus.
  - Gradually scale v2 up and v1 down.
- For precise traffic splitting, use **Azure Application Gateway Ingress Controller (AGIC)** with weight-based routing or **Istio** service mesh with VirtualService traffic splitting.
- Configure **PodDisruptionBudgets (PDB)** to ensure minimum available replicas during rolling updates:
  ```yaml
  spec:
    minAvailable: 2
    selector:
      matchLabels:
        app: payment-api
  ```
- Set `strategy.type: RollingUpdate` with `maxUnavailable: 0` and `maxSurge: 1`.

---

### Q4. 🟡 Scenario: AKS Network Policy

**A security audit finds that all pods in your AKS cluster can communicate with each other freely. You need to restrict the `payments` namespace so it only accepts traffic from the `api-gateway` namespace. How do you implement this?**

**Expected Answer:**
- Enable **Network Policy** on AKS (requires Azure CNI or Calico plugin at cluster creation).
- Apply a NetworkPolicy to the `payments` namespace:
  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: allow-api-gateway-only
    namespace: payments
  spec:
    podSelector: {}
    ingress:
    - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: api-gateway
    policyTypes:
    - Ingress
  ```
- Also add a **default deny-all policy** to the namespace for defense-in-depth.
- Label the `api-gateway` namespace with the matching label.
- Test with `kubectl exec` and `curl` from pods in various namespaces.

---

### Q5. 🔴 Scenario: Secret Management in AKS

**Your pods need to access Azure SQL credentials. A developer suggests storing them in a Kubernetes Secret (base64 encoded). Why is this insufficient, and what is the production-grade approach?**

**Expected Answer:**
- **Why Kubernetes Secrets are insufficient:**
  - Base64 is encoding, not encryption.
  - Secrets stored in etcd are unencrypted by default.
  - Secrets visible to anyone with `kubectl get secret` access in the namespace.
- **Production-grade approach:**
  1. **Azure Key Vault + Secrets Store CSI Driver:**
     - Install `azure-keyvault-secrets-provider` add-on.
     - Create `SecretProviderClass` referencing Key Vault secrets.
     - Secrets are mounted as files or synced as K8s secrets.
     - Access controlled via **Managed Identity** (no credentials needed).
  2. **Enable etcd encryption at rest** in AKS.
  3. Use **Workload Identity** (AAD Pod Identity v2) to assign MSI to pods.
  4. Implement **RBAC** to restrict `get/list` on Kubernetes Secrets per namespace.

---

### Q6. 🟡 Scenario: AKS Persistent Storage Issue

**A stateful application (PostgreSQL) on AKS loses all data whenever the pod restarts. Developers say PVC was configured. What could be wrong?**

**Expected Answer:**
- Check PVC status: `kubectl get pvc -n database`
- Check if PVC is **Bound** — if Pending, the StorageClass may not be provisioning.
- Verify the pod mounts the PVC correctly:
  ```bash
  kubectl describe pod <postgres-pod> -n database
  ```
- **Common causes:**
  - PVC is `emptyDir` (ephemeral) instead of a real persistent volume.
  - PVC bound to a different AZ than the node — AKS PVs are zone-specific with Azure Disk.
  - The pod's `volumeMounts` path is wrong — data written outside the mount path is lost.
  - StorageClass `reclaimPolicy: Delete` — PV deleted when PVC is deleted.
- **Fix:**
  - Use `StorageClass` with `reclaimPolicy: Retain`.
  - Use **Azure Files** for cross-zone, RWX workloads; **Azure Disk** for single-pod RWO.
  - Use `StatefulSet` instead of `Deployment` for stateful apps — guarantees stable PVC binding.

---

### Q7. 🔴 Scenario: AKS Cluster Upgrade Strategy

**You need to upgrade your production AKS cluster from Kubernetes 1.27 to 1.29 without impacting running workloads. Describe your approach.**

**Expected Answer:**
- **Pre-upgrade checklist:**
  - Check deprecated APIs: `kubectl get --all-namespaces` and use `kubectl convert` or `pluto` tool.
  - Review AKS release notes and breaking changes.
  - Test upgrade in Dev/QA cluster first.
  - Ensure PodDisruptionBudgets are configured.
- **Upgrade strategy:**
  1. Upgrade the **Control Plane** first: `az aks upgrade --kubernetes-version 1.28 --name ...` (skip minor versions if needed, upgrade one at a time).
  2. Upgrade **System Node Pool** → then **User Node Pools**.
  3. Use **node pool surge** to add buffer nodes during upgrade: `--max-surge 33%`.
  4. Use **Blue-Green node pool** strategy — create new 1.29 node pool, drain 1.27 nodes, then delete old pool.
- **Post-upgrade:**
  - Validate all workloads are running.
  - Update deprecated API manifests.
  - Monitor via Azure Monitor for Containers.

---

### Q8. 🟡 Scenario: AKS Resource Limits and Quotas

**One team's pods are consuming all CPU on shared nodes, causing `OOMKilled` and throttling for other teams' pods. How do you enforce fair resource usage in a multi-tenant AKS cluster?**

**Expected Answer:**
- Apply **ResourceQuota** per namespace:
  ```yaml
  apiVersion: v1
  kind: ResourceQuota
  metadata:
    name: team-quota
    namespace: team-alpha
  spec:
    hard:
      requests.cpu: "10"
      requests.memory: 20Gi
      limits.cpu: "20"
      limits.memory: 40Gi
  ```
- Apply **LimitRange** to set default limits for pods without explicit limits:
  ```yaml
  apiVersion: v1
  kind: LimitRange
  metadata:
    name: default-limits
    namespace: team-alpha
  spec:
    limits:
    - default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 200m
        memory: 256Mi
      type: Container
  ```
- Use **dedicated node pools per team** with taints and tolerations to isolate workloads.
- Enable **Priority Classes** to ensure critical system pods are never evicted.

---

### Q9. 🔴 Scenario: AKS Ingress and TLS Termination

**Your application on AKS needs to be exposed on `https://api.company.com` with auto-renewing TLS certificates. How do you implement this end to end?**

**Expected Answer:**
- Deploy **NGINX Ingress Controller** via Helm in AKS.
- Install **cert-manager** for automatic certificate management:
  ```bash
  helm install cert-manager jetstack/cert-manager --set installCRDs=true
  ```
- Create a **ClusterIssuer** for Let's Encrypt:
  ```yaml
  apiVersion: cert-manager.io/v1
  kind: ClusterIssuer
  metadata:
    name: letsencrypt-prod
  spec:
    acme:
      server: https://acme-v02.api.letsencrypt.org/directory
      email: devops@company.com
      privateKeySecretRef:
        name: letsencrypt-prod
      solvers:
      - http01:
          ingress:
            class: nginx
  ```
- Create **Ingress** resource:
  ```yaml
  spec:
    tls:
    - hosts: ["api.company.com"]
      secretName: api-tls-secret
    rules:
    - host: api.company.com
      http:
        paths:
        - path: /
          backend:
            service:
              name: api-service
              port:
                number: 80
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  ```
- Point DNS `api.company.com` to the Ingress Controller's External IP (Azure Public IP).

---

### Q10. 🔴 Scenario: AKS Observability and Alerting

**Your SRE team gets customer complaints before they see any alerts. How do you build a comprehensive observability stack on AKS?**

**Expected Answer:**
- **Metrics:**
  - Enable **Container Insights** add-on — sends metrics to Log Analytics.
  - Deploy **Prometheus + Grafana** via `kube-prometheus-stack` Helm chart for custom app metrics.
  - Expose `/metrics` endpoint from apps (Prometheus scrape).
- **Logging:**
  - Container Insights captures `stdout`/`stderr` → Log Analytics.
  - Use **Fluentd/Fluent Bit DaemonSet** to forward logs to Azure Monitor or Elasticsearch.
- **Tracing:**
  - Instrument apps with **OpenTelemetry SDK** → send traces to **Azure Application Insights** or **Jaeger**.
- **Alerting:**
  - Create **Azure Monitor Alert Rules** on CPU, memory, pod restart count, and custom Prometheus metrics.
  - Set **alert thresholds** based on SLO baselines (e.g., alert if 5xx rate > 1%).
  - Integrate alerts with PagerDuty, Teams, or Slack via Action Groups.
- **Dashboards:**
  - Azure Monitor Workbooks for executive-level view.
  - Grafana dashboards for engineering-level view.

---

### Q11. 🟡 Scenario: AKS Pod Identity and Workload Identity

**Your application pod needs to read blobs from Azure Storage without any credentials in the code or environment variables. How do you achieve this?**

**Expected Answer:**
- Use **Azure Workload Identity** (recommended, successor to AAD Pod Identity):
  1. Enable OIDC Issuer on AKS: `az aks update --enable-oidc-issuer`
  2. Enable Workload Identity: `az aks update --enable-workload-identity`
  3. Create a **Managed Identity** (User-Assigned): `az identity create`
  4. Assign `Storage Blob Data Reader` role to the MI on the Storage Account.
  5. Create **Federated Credential** linking the MI to the K8s ServiceAccount.
  6. Annotate the pod's ServiceAccount:
     ```yaml
     annotations:
       azure.workload.identity/client-id: "<managed-identity-client-id>"
     ```
  7. Add label to pod: `azure.workload.identity/use: "true"`
  8. Use **Azure SDK** in application — it auto-picks up the identity via `DefaultAzureCredential`.

---

### Q12. 🔴 Scenario: AKS Cost Optimization

**Your AKS cluster costs are $30,000/month. Leadership asks for a 30% reduction without impacting performance. What strategies do you implement?**

**Expected Answer:**
- **Right-sizing:**
  - Use **AKS Cost Analysis** add-on and **Azure Advisor** recommendations.
  - Identify over-provisioned pods and adjust resource requests/limits.
- **Spot/Low-priority VMs:**
  - Add a **Spot Node Pool** for non-critical, fault-tolerant workloads (up to 90% discount).
  - Use `tolerations` for spot node taints.
- **Cluster Autoscaler:**
  - Enable with aggressive scale-down (`scale-down-delay-after-add: 5m`).
  - Set minimum node count to 0 for dev/QA node pools.
- **Scheduled scaling:**
  - Scale down dev clusters nights and weekends using `az aks nodepool scale` in a Logic App or Azure Automation.
- **Start/Stop AKS cluster:**
  - Stop non-production clusters outside business hours.
- **Reserved Instances:**
  - Purchase **1-year or 3-year Reserved Instances** for production baseline nodes (~40–60% savings).
- **Namespace-level cost allocation:**
  - Tag namespaces and use Azure Cost Management for chargeback.

---

### Q13. 🟡 Scenario: AKS Multi-Region Deployment

**Your application must have 99.99% availability. A single AKS cluster is not enough. How do you design a multi-region AKS architecture?**

**Expected Answer:**
- Deploy AKS clusters in 2+ Azure regions (e.g., East US + West Europe).
- Use **Azure Front Door** as the global load balancer with health probes and automatic failover.
- Use **Azure Container Registry with geo-replication** — images available in both regions.
- Data layer:
  - **Azure SQL Geo-Replication** (active-active or active-passive).
  - **Azure Cosmos DB** with multi-region writes.
- Use **GitOps (Flux/ArgoCD)** to synchronize manifests to both clusters from a central repo.
- Implement **Global DNS with Traffic Manager** or Front Door for region-level failover.
- Test with **chaos engineering** using Azure Chaos Studio — simulate region failure and verify failover.
- RTO/RPO targets: define and test to validate SLAs.

---

### Q14. 🔴 Scenario: AKS Security Hardening

**A penetration test reveals that pods in your AKS cluster can access the Kubernetes API server and escalate privileges. How do you harden the cluster?**

**Expected Answer:**
- **API Server access:**
  - Enable **Authorized IP ranges** to restrict API server access to corporate IPs.
  - Use **Private AKS cluster** — API server accessible only via private endpoint.
- **Pod Security:**
  - Enforce **Pod Security Standards** (`restricted` profile) using OPA/Gatekeeper or Azure Policy add-on.
  - Disallow `privileged: true`, `hostNetwork: true`, `hostPID: true`.
  - Use `readOnlyRootFilesystem: true` and drop all Linux capabilities.
- **RBAC:**
  - Enable **Azure AD integration** for K8s RBAC.
  - Use **ClusterRoles** with least privilege; avoid `cluster-admin` for service accounts.
- **Network:**
  - Enable **Network Policies** (deny-all default).
  - Use **Azure Defender for Containers** for runtime threat detection.
- **Image Security:**
  - Enable **Defender for Containers** image scanning in ACR.
  - Use **Admission Controllers** (OPA/Gatekeeper) to block images from non-trusted registries.
- **Audit Logging:**
  - Enable **K8s audit logs** → send to Log Analytics for SIEM.

---

### Q15. 🔴 Scenario: Debugging a Memory Leak in AKS

**Your application pods show steadily increasing memory usage over 24 hours and eventually get OOMKilled. How do you diagnose and resolve this in AKS?**

**Expected Answer:**
- **Confirm the pattern:**
  ```bash
  kubectl top pods -n <namespace>
  kubectl describe pod <pod-name>  # Look for OOMKilled in Last State
  ```
- **Monitoring:**
  - Review memory metrics in **Container Insights** → View per-container memory over time.
  - Set up **Prometheus alert** for memory usage > 80% of limit sustained for 5 minutes.
- **Application-level diagnosis:**
  - Enable **heap dumps** or **memory profiling** (e.g., `jmap` for Java, `memory_profiler` for Python).
  - Use **Application Insights Profiler** for .NET apps.
  - Attach a sidecar debugging container using `kubectl debug`.
- **Short-term mitigation:**
  - Increase memory limit temporarily.
  - Configure automatic pod restart via liveness probe with memory threshold.
  - Enable **Vertical Pod Autoscaler (VPA)** in recommendation mode.
- **Long-term fix:**
  - Fix the memory leak in application code.
  - Add memory usage to CI regression tests.
  - Set up **automated memory profiling** in load tests.

---

---

# Bonus: Cross-Topic Scenario Questions

---

### Q1. 🔴 Full DevOps Pipeline to AKS

**Walk me through the complete CI/CD flow: a developer pushes code → tests run → image built → deployed to AKS production with zero downtime.**

> *Expected: Azure Repos → Azure Pipelines (CI: test, scan, build, push to ACR) → Azure Pipelines (CD: update K8s manifests or Helm values → kubectl apply with rolling update strategy) → Azure Monitor for post-deploy health gate.*

---

### Q2. 🔴 GitOps with Flux on AKS

**Your team wants to adopt GitOps for AKS deployments. How do you set up Flux v2 with Azure DevOps Repos?**

> *Expected: Install Flux on AKS cluster → configure `GitRepository` source pointing to Azure DevOps Repo (with PAT or SSH deploy key) → create `Kustomization` or `HelmRelease` resources → Flux reconciles cluster state every 5 min → any manual kubectl change gets overwritten → PR-based workflow enforces all changes through Git.*

---

### Q3. 🟡 Incident: AKS Cluster Full, Nodes at 100%

**At 2 AM, PagerDuty fires — cluster nodes are at 100% CPU, pods are being evicted. Walk me through your incident response.**

> *Expected: Check metrics (`kubectl top nodes`), identify runaway pod (`kubectl top pods --all-namespaces --sort-by=cpu`), set resource limits, cordon the noisy node, trigger Cluster Autoscaler, review HPA settings, write post-mortem.*

---

*End of Document*

---

> 💡 **Pro Tip for Candidates:** Always answer scenario questions with **Observe → Diagnose → Fix → Prevent** structure. Interviewers value systematic thinking over memorized answers.

> 📌 **Technologies Referenced:** Azure DevOps, Azure Pipelines, Azure Repos, Azure Artifacts, AKS, ACR, Azure Key Vault, Helm, Flux, ArgoCD, cert-manager, KEDA, Prometheus, Grafana, Azure Monitor, Azure Front Door, Workload Identity, OPA/Gatekeeper.