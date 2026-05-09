# Azure Key Vault Interview Questions

---

## Beginner Questions

1. What is Azure Key Vault and what types of objects does it store?
2. What is the difference between secrets, keys, and certificates in Azure Key Vault?
3. What are the two pricing tiers of Azure Key Vault and how do they differ?
4. What is a soft-delete in Azure Key Vault and why is it important?
5. What is purge protection in Azure Key Vault?
6. How do you authenticate to Azure Key Vault from an application?
7. What is a managed identity and how does it simplify Key Vault access?
8. What is an access policy in Azure Key Vault?
9. What is the difference between Key Vault access policies and Azure RBAC for Key Vault?
10. How do you create a secret in Azure Key Vault using the Azure CLI?
11. What is a secret version in Azure Key Vault?
12. What is a Key Vault reference in Azure App Service?
13. What is the difference between hardware-protected keys (HSM) and software-protected keys?
14. What is a certificate in Azure Key Vault and how does it differ from a secret?
15. What is the Key Vault Secrets Provider for AKS?
16. What is the maximum size of a secret value in Azure Key Vault?
17. What is a Key Vault firewall and how does it restrict access?
18. What is the difference between a Key Vault private endpoint and a service endpoint?
19. How do you enable diagnostic logging for Azure Key Vault?
20. What is the Key Vault REST API and how is it used?

---

## Intermediate Questions

1. How does Azure Key Vault implement envelope encryption?
2. What is the difference between Key Vault Standard and Premium tiers for HSM-backed keys?
3. How do you configure Key Vault to use a managed HSM?
4. What is the Key Vault Secrets Store CSI Driver and how does it work with AKS?
5. How do you configure secret rotation in Azure Key Vault?
6. What is the Event Grid integration for Key Vault and how is it used for rotation notifications?
7. How do you configure Key Vault access for a multi-tenant application?
8. What is the difference between system-assigned and user-assigned managed identities for Key Vault access?
9. How do you implement Key Vault references in Azure Functions?
10. How do you configure Key Vault for certificate auto-renewal?
11. What is the Key Vault Certificate Authority integration?
12. How do you configure Key Vault network access rules?
13. What is the difference between Key Vault soft-delete retention period and purge protection?
14. How do you implement Key Vault backup and restore?
15. What is the Key Vault managed storage account feature?
16. How do you configure Key Vault for cross-subscription access?
17. What is the Key Vault Contributor role vs Key Vault Secrets Officer role?
18. How do you implement Key Vault access auditing?
19. What is the Key Vault throttling limit and how do you handle it?
20. How do you configure Key Vault for a private endpoint with DNS integration?

---

## Advanced Questions

1. How does Azure Key Vault implement FIPS 140-2 Level 2 and Level 3 compliance?
2. What is Azure Dedicated HSM and how does it differ from Key Vault Managed HSM?
3. How does Key Vault implement key versioning and how does it affect encryption operations?
4. What is the Key Vault security domain and how is it used in Managed HSM?
5. How does Key Vault implement bring-your-own-key (BYOK) for customer-managed keys?
6. What is the difference between Key Vault customer-managed keys and platform-managed keys for Azure Storage encryption?
7. How does Key Vault handle key rotation for Azure Disk Encryption?
8. What is the Key Vault Managed HSM role-based access control model?
9. How does Key Vault implement geographic redundancy and failover?
10. What are the Key Vault service limits and how do you design around them?
11. How does Key Vault implement the principle of separation of duties for key management?
12. What is the Key Vault certificate lifecycle management and how does it integrate with DigiCert and GlobalSign?
13. How does Key Vault handle concurrent access and what are the consistency guarantees?
14. What is the Key Vault private link architecture and how does DNS resolution work?
15. How does Key Vault integrate with Azure Policy for compliance enforcement?

---

## Scenario-Based Questions

1. Your AKS application needs to access database credentials stored in Key Vault without using static credentials. How do you implement this?
2. A Key Vault secret containing a database password needs to be rotated every 90 days with zero application downtime. How do you implement this?
3. Your organization requires all Azure Storage accounts to use customer-managed keys stored in Key Vault. How do you implement and manage this?
4. A developer accidentally deleted a Key Vault secret that is used by a production application. How do you recover?
5. Your application is experiencing Key Vault throttling errors during peak load. How do you diagnose and resolve this?
6. You need to implement a multi-region Key Vault strategy for a globally distributed application. How do you design this?
7. A compliance audit requires proof that all cryptographic keys are stored in HSM-backed Key Vault. How do you demonstrate this?
8. Your CI/CD pipeline needs to access Key Vault secrets without storing credentials in the pipeline. How do you implement this?
9. You need to implement a Key Vault access model where developers can read secrets but cannot delete or modify them. How do you configure this?
10. A Key Vault private endpoint DNS configuration change causes application connectivity failures. How do you diagnose and resolve?

---

## Troubleshooting Questions

1. An application is receiving 403 Forbidden errors when accessing Key Vault. How do you diagnose the access issue?
2. Key Vault secret rotation is not triggering the expected Event Grid notification. How do you troubleshoot?
3. The Key Vault Secrets Store CSI Driver in AKS is not mounting secrets. How do you diagnose?
4. Key Vault certificate auto-renewal is failing. How do you investigate the root cause?
5. An application is experiencing intermittent Key Vault access failures. How do you diagnose?
6. Key Vault firewall rules are blocking access from an Azure service. How do you troubleshoot?
7. A Key Vault private endpoint is configured but DNS resolution is returning the public IP. How do you diagnose?
8. Key Vault throttling is causing application errors. How do you identify the throttling pattern and resolve it?
9. A managed identity cannot access Key Vault despite having the correct access policy. How do you troubleshoot?
10. Key Vault backup restore is failing. How do you diagnose the issue?

---

## Production Incident Questions

1. A Key Vault containing production secrets becomes inaccessible due to a network configuration change. How do you respond?
2. Key Vault purge protection prevents recovery of accidentally deleted secrets needed for production. How do you handle this?
3. A Key Vault access policy change accidentally removes all application access, causing widespread service failures. How do you recover?
4. Key Vault throttling causes a cascading failure across multiple services that share the same vault. How do you respond?
5. A Key Vault private endpoint DNS change causes all services to fail to resolve Key Vault. How do you recover?
6. A Key Vault customer-managed key is accidentally deleted, causing Azure Storage to become inaccessible. How do you respond?
7. Key Vault certificate expiry causes TLS failures across multiple Application Gateway instances. How do you handle this?
8. A Key Vault is accidentally deleted in production. How do you recover using soft-delete?
9. Key Vault managed identity credentials are compromised. What is your incident response?
10. A Key Vault firewall rule change blocks all access from AKS pods. How do you recover?

---

## Architecture Design Questions

1. How do you design a Key Vault architecture for a large enterprise with multiple teams and applications?
2. How do you architect Key Vault for a multi-region application with local secret access?
3. How do you design the secret rotation architecture for a microservices platform?
4. How do you architect Key Vault for a zero-trust security model?
5. How do you design Key Vault integration for AKS workloads at scale?
6. How do you architect Key Vault for compliance with FIPS 140-2 Level 3 requirements?
7. How do you design the Key Vault access model for a multi-tenant SaaS platform?
8. How do you architect Key Vault for disaster recovery?
9. How do you design the certificate lifecycle management architecture using Key Vault?
10. How do you architect Key Vault for a DevSecOps pipeline?

---

## Security Questions

1. How do you implement the principle of least privilege for Key Vault access?
2. What is the difference between Key Vault access policies and Azure RBAC and which should you use?
3. How do you prevent unauthorized access to Key Vault using network controls?
4. How do you implement Key Vault access auditing and alerting?
5. How do you detect and respond to unauthorized Key Vault access attempts?
6. How do you implement key rotation without application downtime?
7. How do you secure Key Vault in a CI/CD pipeline?
8. How do you implement separation of duties for Key Vault key management?
9. How do you protect against insider threats using Key Vault?
10. How do you implement compliance controls for Key Vault in a regulated environment?

---

## Cost Optimization Questions

1. What are the cost components of Azure Key Vault?
2. How do you optimize Key Vault costs for a high-throughput application?
3. What is the cost difference between Key Vault Standard and Premium tiers?
4. How do you optimize Key Vault costs by implementing caching in your application?
5. What is the cost impact of using Managed HSM vs Premium Key Vault?
6. How do you monitor and alert on Key Vault transaction costs?
7. How do you optimize Key Vault costs for a multi-region deployment?
8. What are the cost implications of storing certificates vs secrets in Key Vault?
9. How do you right-size Key Vault usage based on actual transaction patterns?
10. How do you use Azure Cost Management to track Key Vault spending?

---

## Hands-On Practical Questions

1. Write the Azure CLI command to create a Key Vault with soft-delete and purge protection enabled.
2. How do you grant a managed identity access to Key Vault secrets using Azure RBAC?
3. Write the Azure CLI command to create a secret with an expiry date in Key Vault.
4. How do you configure the Key Vault Secrets Store CSI Driver for AKS?
5. How do you rotate a Key Vault secret and update all consuming applications?
6. Write the Azure CLI command to recover a soft-deleted Key Vault secret.
7. How do you configure Key Vault network access rules to allow access only from specific subnets?
8. How do you create a Key Vault certificate with auto-renewal using Azure CLI?
9. How do you configure Key Vault diagnostic logs to send to Log Analytics?
10. How do you implement Key Vault references in an Azure Function app?

---

## CI/CD Questions

1. How do you access Key Vault secrets in an Azure DevOps pipeline without storing credentials?
2. How do you use GitHub Actions OIDC to authenticate to Key Vault?
3. How do you implement secret rotation as part of a CI/CD pipeline?
4. How do you validate Key Vault access in a deployment pipeline?
5. How do you manage Key Vault access policies as code in a CI/CD pipeline?
6. How do you implement Key Vault secret versioning in a deployment pipeline?
7. How do you handle Key Vault throttling in a CI/CD pipeline with many parallel jobs?
8. How do you implement Key Vault secret scanning to prevent secrets from being committed to code?
9. How do you automate Key Vault certificate renewal in a CI/CD pipeline?
10. How do you implement Key Vault configuration management across multiple environments?

---

## Monitoring & Observability Questions

1. What diagnostic logs does Azure Key Vault provide?
2. How do you monitor Key Vault access patterns using Azure Monitor?
3. How do you set up alerts for Key Vault secret expiry?
4. How do you monitor Key Vault throttling and set up alerts?
5. How do you audit Key Vault operations for compliance reporting?
6. How do you detect unauthorized access attempts to Key Vault?
7. How do you monitor Key Vault availability and set up alerts?
8. How do you track Key Vault secret rotation compliance?
9. How do you implement Key Vault health monitoring in a production environment?
10. How do you set up a dashboard for Key Vault operational metrics?

---

## Terraform/IaC Questions

1. How do you provision an Azure Key Vault with access policies using Terraform?
2. How do you manage Key Vault secrets in Terraform without storing values in state?
3. How do you configure Key Vault RBAC role assignments using Terraform?
4. How do you manage Key Vault network access rules and private endpoints using Terraform?
5. How do you implement Key Vault soft-delete and purge protection in Terraform?
