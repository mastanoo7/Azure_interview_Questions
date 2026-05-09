# Azure AD (Microsoft Entra ID) Interview Questions

> Enterprise-grade interview questions for Azure AD / Microsoft Entra ID covering identity architecture, security, governance, hybrid identity, automation, and production operations. Questions only — no answers provided.

---

## Table of Contents

1. [Beginner Questions](#beginner-questions)
2. [Intermediate Questions](#intermediate-questions)
3. [Advanced Questions](#advanced-questions)
4. [Scenario-Based Questions](#scenario-based-questions)
5. [Troubleshooting Questions](#troubleshooting-questions)
6. [Production Incident Questions](#production-incident-questions)
7. [Architecture Design Questions](#architecture-design-questions)
8. [Security Questions](#security-questions)
9. [Identity & Access Management Questions](#identity--access-management-questions)
10. [RBAC Questions](#rbac-questions)
11. [Conditional Access Questions](#conditional-access-questions)
12. [MFA Questions](#mfa-questions)
13. [Managed Identity Questions](#managed-identity-questions)
14. [SSO/Federation Questions](#ssofederation-questions)
15. [Hybrid Identity Questions](#hybrid-identity-questions)
16. [Monitoring & Audit Questions](#monitoring--audit-questions)
17. [Terraform/IaC Questions](#terraformiac-questions)

---

## Beginner Questions

1. What is Microsoft Entra ID (formerly Azure Active Directory) and how does it differ from on-premises Active Directory Domain Services (AD DS)?
2. What is a tenant in Microsoft Entra ID and how is it scoped?
3. What is the difference between authentication and authorization in the context of Entra ID?
4. What are the main object types in Entra ID (users, groups, service principals, managed identities)?
5. What is the difference between a Microsoft account and a work/school account in Entra ID?
6. What is an App Registration in Entra ID and when would you create one?
7. What is the difference between an App Registration and an Enterprise Application in Entra ID?
8. What is a Service Principal and how does it relate to an App Registration?
9. What is the purpose of the Entra ID directory role "Global Administrator"?
10. What is the difference between a security group and a Microsoft 365 group in Entra ID?
11. What is a guest user (B2B) in Entra ID and how is it different from a member user?
12. What is the purpose of the Entra ID "Sign-in logs" and where can you access them?
13. What is Multi-Factor Authentication (MFA) and why is it important in Entra ID?
14. What is Single Sign-On (SSO) and how does Entra ID enable it?
15. What is the difference between delegated permissions and application permissions in Entra ID?
16. What is OAuth 2.0 and how does Entra ID implement it?
17. What is OpenID Connect (OIDC) and how does it extend OAuth 2.0?
18. What is SAML 2.0 and when would you use it over OIDC for SSO?
19. What is the purpose of the Entra ID "Access Panel" (My Apps portal)?
20. What is a Conditional Access policy and what problem does it solve?

---

## Intermediate Questions

21. What is the difference between Entra ID Free, P1, and P2 license tiers and what features are gated behind each?
22. How does the OAuth 2.0 authorization code flow work in Entra ID, and when would you use it versus the client credentials flow?
23. What is the Microsoft Authentication Library (MSAL) and how does it differ from ADAL?
24. How do you configure an App Registration to expose an API and define OAuth 2.0 scopes?
25. What is the difference between a client secret and a certificate credential for a Service Principal, and which is preferred in production?
26. How does Entra ID handle token lifetimes and what is the Continuous Access Evaluation (CAE) feature?
27. What is the difference between ID tokens, access tokens, and refresh tokens in Entra ID?
28. How does Entra ID B2B collaboration work and what are the invitation redemption flows?
29. What is Entra ID B2C and how does it differ from B2B collaboration?
30. What is Privileged Identity Management (PIM) and what problems does it solve?
31. How does PIM just-in-time (JIT) access work for Azure AD roles and Azure resource roles?
32. What is an Access Review in Entra ID and when should you configure one?
33. What is Identity Protection in Entra ID and what types of risk detections does it provide?
34. What is the difference between user risk and sign-in risk in Identity Protection?
35. How does Entra ID handle device registration and what are the different device join states (registered, joined, hybrid joined)?
36. What is the difference between Azure AD Join and Hybrid Azure AD Join?
37. What is Seamless SSO and how does it work for hybrid identity scenarios?
38. What is Password Hash Synchronization (PHS) and how does it work in Azure AD Connect?
39. What is Pass-Through Authentication (PTA) and how does it differ from PHS?
40. What is Active Directory Federation Services (AD FS) and when would you still use it over PHS/PTA?
41. What is the Entra ID Application Proxy and what use case does it address?
42. What is Cross-Tenant Access Settings in Entra ID and how does it control B2B collaboration?
43. How do you configure group-based licensing in Entra ID?
44. What is the purpose of Administrative Units in Entra ID?
45. How does Entra ID handle emergency access (break-glass) accounts and what are the best practices?

---

## Advanced Questions

46. Explain the internal architecture of an Entra ID token — what claims are included in a JWT access token and how are they validated?
47. What is the difference between v1.0 and v2.0 Entra ID endpoints and what are the implications for token format and scope handling?
48. How does Entra ID implement the OAuth 2.0 On-Behalf-Of (OBO) flow and when is it used in microservices architectures?
49. What is the Entra ID token cache and how does MSAL manage token acquisition, caching, and silent refresh?
50. How does Continuous Access Evaluation (CAE) work at a protocol level and what events trigger immediate token revocation?
51. What is the Workload Identity Federation (WIF) feature in Entra ID and how does it eliminate the need for client secrets in CI/CD pipelines?
52. How does AKS Workload Identity work with Entra ID, and how does it differ from AAD Pod Identity (the deprecated approach)?
53. What is the difference between system-assigned and user-assigned Managed Identities, and what are the operational trade-offs?
54. How does the Managed Identity token acquisition flow work internally (IMDS endpoint, token caching, rotation)?
55. What is Entra ID's implementation of the SCIM 2.0 protocol for automated user provisioning?
56. How does Entra ID handle claims mapping and token customization using claims mapping policies?
57. What is the difference between application-level and tenant-level Conditional Access policies, and how do policy evaluation and grant controls interact?
58. How does Entra ID implement the Zero Trust network access model and what role does Conditional Access play?
59. What is Entra Verified ID (decentralized identity) and how does it use the W3C DID/VC standards?
60. How does Entra ID handle cross-tenant synchronization and what are the limitations compared to B2B collaboration?
61. What is the Entra ID Global Secure Access (SSE) service and how does it relate to ZTNA and SWG capabilities?
62. How does Entra ID Permission Management (CIEM) work and what cloud platforms does it support?
63. What is the difference between Entra ID roles (directory roles) and Azure RBAC roles, and how do they interact?
64. How does Entra ID handle token binding and proof-of-possession (PoP) tokens for enhanced security?
65. What is the Entra ID Tenant Restrictions v2 feature and how does it prevent data exfiltration to unauthorized tenants?

---

## Scenario-Based Questions

66. A developer reports that their application is getting "AADSTS50011: The reply URL specified in the request does not match the reply URLs configured for the application." How do you diagnose and resolve this?
67. A service principal used by a CI/CD pipeline has its client secret expiring in 7 days. What is your remediation plan and how do you prevent this from happening again?
68. Users in your organization are complaining that they are being prompted for MFA every time they open a new browser tab. What could be causing this and how do you fix it?
69. A new acquisition requires you to give 500 external users access to specific Azure resources within 48 hours. How do you architect the identity onboarding process?
70. Your organization needs to enforce that all access to the Azure portal from non-corporate devices is blocked, but mobile apps should still work. How do you configure this using Conditional Access?
71. A critical application uses a Service Principal with Owner permissions on a subscription. Security has flagged this. How do you remediate it without breaking the application?
72. You need to implement just-in-time access for your production subscription so that no one has standing privileged access. How do you design this using PIM?
73. A user's account has been flagged as "high risk" by Identity Protection. What is your incident response process?
74. Your AKS workloads need to access Azure Key Vault secrets without storing any credentials. How do you implement this end-to-end?
75. You need to implement SSO for a legacy application that only supports SAML 2.0 and cannot be modified. How do you configure this in Entra ID?
76. A third-party SaaS application needs read access to your users' calendar data via Microsoft Graph. How do you configure this securely with least privilege?
77. Your organization is merging with another company that has its own Entra ID tenant. How do you design the identity strategy for the merged organization?
78. You need to ensure that all service principals in your tenant have certificate credentials instead of client secrets. How do you audit and enforce this at scale?
79. A GitHub Actions workflow needs to deploy to Azure without storing any secrets in GitHub. How do you implement this using Workload Identity Federation?
80. Your organization requires that all privileged role assignments go through an approval workflow with a business justification. How do you implement this?

---

## Troubleshooting Questions

81. A user cannot sign in and receives error "AADSTS50020: User account from identity provider does not exist in tenant." What are the possible causes and how do you investigate?
82. An application is receiving "AADSTS65001: The user or administrator has not consented to use the application." How do you resolve this for both individual users and tenant-wide?
83. A Managed Identity is failing to acquire a token with a 400 error from the IMDS endpoint. What are the diagnostic steps?
84. A Conditional Access policy is blocking users unexpectedly. How do you use the "What If" tool and sign-in logs to diagnose which policy is responsible?
85. Azure AD Connect sync is failing with a "connector space" error and users are not being synchronized. What is your troubleshooting approach?
86. A Service Principal is getting "Insufficient privileges to complete the operation" even though it has been assigned the correct role. What are the common causes?
87. Users are being prompted for MFA even though they are on a named location that should be excluded. How do you diagnose this?
88. An application registered in Entra ID is not appearing in the Enterprise Applications list for users. What could be the cause?
89. PIM role activation is failing with "Your request could not be processed." What are the possible causes and resolution steps?
90. A user's refresh token has been revoked but they are still able to access resources. How is this possible and how do you force immediate session termination?
91. Entra ID B2B guest users cannot access a SharePoint site even though they have been added to the correct group. What are the troubleshooting steps?
92. An application is intermittently failing to acquire tokens with "AADSTS700016: Application with identifier was not found in the directory." What causes this and how do you fix it?
93. The sign-in logs show a large number of failed sign-in attempts from unfamiliar IP addresses. How do you investigate and respond to this potential attack?
94. A user reports that their MFA methods are not working after getting a new phone. How do you help them regain access securely?
95. Azure AD Application Proxy connector is not registering with the Entra ID service. What are the network and configuration requirements to check?

---

## Production Incident Questions

96. At 2 AM, your monitoring alerts that 100% of sign-ins to a critical business application are failing with "AADSTS700082: The refresh token has expired." What is your immediate response and root cause analysis process?
97. A Global Administrator account has been compromised. Walk through your complete incident response procedure from detection to recovery.
98. Your organization's Conditional Access policies were accidentally deleted by a junior admin. How do you recover and what controls do you put in place to prevent recurrence?
99. Azure AD Connect has stopped synchronizing and users created in on-premises AD are not appearing in Entra ID. This is blocking new employee onboarding. How do you handle this P1 incident?
100. A production application's Service Principal client secret expired at midnight, causing a complete service outage. What is your immediate remediation and how do you prevent this in the future?
101. Identity Protection has triggered a high-risk alert on 50 user accounts simultaneously, suggesting a credential stuffing attack. What is your incident response playbook?
102. Your PIM configuration was modified and all eligible role assignments were removed, locking out all privileged users. How do you recover access using break-glass accounts?
103. A Managed Identity used by a critical Azure Function is suddenly unable to access Azure SQL Database, causing application errors. How do you diagnose and resolve this in production?
104. Entra ID is experiencing a regional outage affecting authentication for your applications. What is your business continuity plan and how do you communicate with stakeholders?
105. A rogue application was granted tenant-wide admin consent by a user who was phished. How do you detect, contain, and remediate this OAuth consent attack?
106. Your organization's SAML federation with a critical SaaS provider has broken after a certificate rotation. How do you restore SSO access for 2,000 users as quickly as possible?
107. A developer accidentally committed a Service Principal client secret to a public GitHub repository. What is your immediate response and remediation process?
108. Entra ID B2B invitations are not being delivered to external users, blocking a critical project collaboration. How do you diagnose and resolve this?
109. A Conditional Access policy change caused a lockout of all users from a specific country, including your own team. How do you recover without physical access to the Azure portal?
110. Your organization's token signing certificate in Entra ID is expiring in 24 hours and was not caught by monitoring. What is the impact and how do you perform an emergency rotation?

---

## Architecture Design Questions

111. Design an identity architecture for a large enterprise with 50,000 employees, multiple subsidiaries, and a hybrid on-premises/cloud environment. What are the key design decisions?
112. How would you design a multi-tenant SaaS application on Azure that needs to support customers from different Entra ID tenants with their own SSO configurations?
113. Design a Zero Trust identity architecture for an organization migrating from a perimeter-based security model. What Entra ID features are central to this design?
114. How would you architect the identity and access management strategy for a microservices application deployed on AKS, where each service needs to access different Azure resources?
115. Design a Privileged Access Workstation (PAW) and privileged identity strategy for a financial services organization with strict regulatory requirements.
116. How would you design the Entra ID tenant structure for a global organization with data residency requirements in the EU, US, and APAC regions?
117. Design an identity governance framework using Entra ID that covers the full joiner-mover-leaver lifecycle for employees and contractors.
118. How would you architect a federated identity solution that supports both Entra ID and AWS IAM Identity Center for a multi-cloud organization?
119. Design the authentication and authorization architecture for a mobile application that needs to support both consumer (B2C) and enterprise (B2B) users.
120. How would you design an emergency access strategy for Entra ID that ensures business continuity during identity service outages while maintaining security controls?

---

## Security Questions

121. What is the principle of least privilege as applied to Entra ID, and how do you enforce it at scale across thousands of service principals and users?
122. How do you detect and prevent OAuth consent phishing attacks in Entra ID, and what tenant-level controls can you implement?
123. What is the Entra ID Secure Score and how do you use it to prioritize security improvements in your tenant?
124. How do you implement a comprehensive secrets management strategy that eliminates client secrets from service principals in favor of certificate credentials and Workload Identity Federation?
125. What are the security risks of over-privileged App Registrations with tenant-wide admin consent, and how do you audit and remediate them?
126. How do you harden an Entra ID tenant against common attack vectors such as password spray, MFA fatigue attacks, and token theft?
127. What is the role of Entra ID Identity Protection in a defense-in-depth security strategy, and how do you tune risk policies to minimize false positives?
128. How do you implement Privileged Access Management (PAM) using PIM to enforce time-bound, approval-gated access to sensitive roles?
129. What are the security implications of Entra ID guest (B2B) users and how do you govern external identity access at scale?
130. How do you implement a comprehensive audit and compliance strategy for Entra ID that satisfies SOC 2, ISO 27001, and regulatory requirements?

---

## Identity & Access Management Questions

131. What is the difference between Entra ID directory roles and custom roles, and when would you create a custom role?
132. How does Entra ID handle dynamic group membership and what are the performance implications of complex membership rules?
133. What is Entitlement Management in Entra ID Identity Governance and how does it differ from direct group assignment?
134. How do you implement a self-service access request workflow using Entra ID Access Packages?
135. What is the difference between application consent and admin consent in Entra ID, and how do you manage the consent framework at enterprise scale?
136. How does Entra ID handle user provisioning and deprovisioning to SaaS applications using SCIM?
137. What is the Entra ID HR-driven provisioning feature and how does it integrate with Workday or SAP SuccessFactors?
138. How do you implement separation of duties (SoD) controls in Entra ID to prevent conflicting role assignments?
139. What is the difference between direct assignment, group assignment, and application role assignment in Entra ID?
140. How do you manage the lifecycle of service principals and app registrations at enterprise scale, including rotation, monitoring, and decommissioning?

---

## RBAC Questions

141. What is the difference between Azure RBAC and Entra ID RBAC, and how do they interact when securing Azure resources?
142. How do you design a custom Azure RBAC role that grants the minimum permissions needed for a specific operational task?
143. What is the difference between role assignment scope levels (management group, subscription, resource group, resource) and when do you use each?
144. How does Azure RBAC role inheritance work and what are the implications for deny assignments?
145. What is the difference between "Owner," "Contributor," and "User Access Administrator" built-in roles, and what are the security risks of each?
146. How do you audit all role assignments across a large Azure environment with multiple subscriptions and management groups?
147. What is the purpose of the "Reader" role versus custom read-only roles, and when would you create a custom read-only role?
148. How do you implement RBAC for AKS clusters using both Azure RBAC and Kubernetes RBAC, and how do they integrate with Entra ID?
149. What are the limitations of Azure RBAC (maximum role assignments per subscription, etc.) and how do you work around them?
150. How do you implement RBAC governance to ensure that privileged role assignments are regularly reviewed and recertified?

---

## Conditional Access Questions

151. What are the components of a Conditional Access policy (assignments, conditions, access controls) and how do they interact?
152. What is the difference between "Grant" and "Session" controls in Conditional Access, and give examples of each?
153. How do you implement a Conditional Access policy that enforces MFA only for risky sign-ins while allowing passwordless authentication for compliant devices?
154. What is the "Report-only" mode in Conditional Access and how do you use it safely before enabling a new policy?
155. How do you handle Conditional Access policy conflicts when multiple policies apply to the same user and resource?
156. What are Named Locations in Conditional Access and how do you use them to create location-based access controls?
157. How do you implement Conditional Access for Azure DevOps and GitHub to enforce corporate device compliance?
158. What is Continuous Access Evaluation (CAE) and how does it enhance Conditional Access enforcement beyond token lifetime?
159. How do you design Conditional Access policies for a hybrid workforce with employees, contractors, and partners accessing different resources?
160. What are the Conditional Access policy exclusions best practices, and how do you audit and review exclusions regularly?

---

## MFA Questions

161. What are the different MFA methods supported by Entra ID and what are the security trade-offs of each (SMS, authenticator app, FIDO2, Windows Hello)?
162. What is the difference between per-user MFA, Security Defaults, and Conditional Access-based MFA in Entra ID?
163. How does the Microsoft Authenticator app's number matching feature protect against MFA fatigue attacks?
164. What is FIDO2 passwordless authentication and how do you deploy it at enterprise scale using Entra ID?
165. How do you handle MFA registration for new employees as part of the onboarding process?
166. What is the Temporary Access Pass (TAP) feature in Entra ID and when should you use it?
167. How do you configure MFA registration campaigns to drive adoption across an organization?
168. What is the Authentication Methods policy in Entra ID and how does it differ from the legacy MFA settings?
169. How do you implement MFA for service accounts and automation scenarios where interactive authentication is not possible?
170. What are the MFA bypass scenarios (trusted IPs, compliant devices, token binding) and what are the security risks of each?

---

## Managed Identity Questions

171. What is the difference between a Managed Identity and a Service Principal, and when would you use each?
172. How does the Azure Instance Metadata Service (IMDS) endpoint work for Managed Identity token acquisition?
173. What are the limitations of system-assigned Managed Identities compared to user-assigned Managed Identities in terms of lifecycle management?
174. How do you assign a user-assigned Managed Identity to multiple Azure resources and what are the governance implications?
175. How does Managed Identity work with Azure Key Vault for secretless secret access, and what RBAC roles are required?
176. How do you use a Managed Identity to authenticate to Azure SQL Database without a connection string password?
177. What is the Managed Identity token caching behavior and how does it affect application performance and reliability?
178. How do you troubleshoot Managed Identity authentication failures in an Azure Function or App Service?
179. How does AKS Workload Identity differ from Managed Identity, and when would you use Workload Identity Federation instead?
180. How do you audit which resources are using Managed Identities and what permissions they have been granted across a large Azure environment?

---

## SSO/Federation Questions

181. What is the difference between SP-initiated and IdP-initiated SSO in SAML 2.0, and what are the security implications of each?
182. How do you configure SAML-based SSO for an enterprise application in Entra ID, including certificate management and attribute mapping?
183. What is WS-Federation and when would you encounter it in modern enterprise identity scenarios?
184. How does Entra ID implement OpenID Connect for SSO, and what is the difference between the implicit flow and authorization code flow with PKCE?
185. What is the difference between federated identity and synchronized identity in hybrid Entra ID deployments?
186. How do you configure Entra ID as an identity provider (IdP) for AWS using SAML federation?
187. What is the Entra ID Application Proxy and how does it enable SSO for on-premises applications without a VPN?
188. How do you handle SAML certificate rotation for federated applications without causing an SSO outage?
189. What is the difference between Entra ID External Identities (B2B) and Entra ID B2C for customer-facing applications?
190. How do you implement SSO for a multi-cloud environment where users need seamless access to both Azure and GCP resources?

---

## Hybrid Identity Questions

191. What are the three hybrid identity authentication methods in Entra ID (PHS, PTA, Federation) and what are the trade-offs of each?
192. How does Azure AD Connect work at a technical level — what are the connector spaces, metaverse, and synchronization rules?
193. What is Azure AD Connect Cloud Sync and how does it differ from Azure AD Connect (full sync engine)?
194. How do you design the Azure AD Connect topology for a large enterprise with multiple Active Directory forests?
195. What is the Azure AD Connect staging mode and how do you use it for disaster recovery?
196. How does Hybrid Azure AD Join work and what are the prerequisites for Windows 10/11 devices?
197. What is the difference between Hybrid Azure AD Join and Entra ID Join, and which should you choose for new device deployments?
198. How do you troubleshoot Azure AD Connect synchronization errors, including attribute-level conflicts and object-level errors?
199. What is the impact of on-premises Active Directory outages on Entra ID authentication when using PHS versus PTA versus Federation?
200. How do you migrate from AD FS to Password Hash Synchronization while minimizing user impact and maintaining SSO?

---

## Monitoring & Audit Questions

201. What are the key log sources in Entra ID (sign-in logs, audit logs, provisioning logs, risk detections) and what does each contain?
202. How do you configure Entra ID diagnostic settings to stream logs to a Log Analytics workspace, Event Hub, or Storage Account?
203. What KQL queries would you write to detect suspicious sign-in patterns such as impossible travel, unfamiliar locations, or token anomalies?
204. How do you set up alerting for critical Entra ID events such as Global Administrator role assignments, MFA method changes, or Conditional Access policy modifications?
205. What is the Entra ID Identity Protection risk report and how do you integrate it with your SIEM for automated response?
206. How do you monitor Service Principal activity and detect anomalous API access patterns using Entra ID audit logs?
207. What are the retention periods for Entra ID logs and how do you implement long-term retention for compliance requirements?
208. How do you use Microsoft Sentinel with Entra ID data connectors to build identity threat detection use cases?
209. What metrics and KPIs would you track to measure the health and security posture of your Entra ID tenant?
210. How do you implement a comprehensive monitoring strategy for Azure AD Connect synchronization health and alert on sync failures?

---

## Terraform/IaC Questions

211. How do you authenticate the Terraform AzureAD provider (`hashicorp/azuread`) to Entra ID, and what are the security best practices for CI/CD pipelines?
212. How do you manage Entra ID App Registrations and Service Principals using Terraform, including client secret rotation?
213. What are the Terraform resources for creating and managing Conditional Access policies (`azuread_conditional_access_policy`) and what are the common pitfalls?
214. How do you manage Entra ID group membership and dynamic groups using Terraform without causing drift?
215. How do you use Terraform to configure PIM role eligibility assignments (`azuread_privileged_access_group_eligibility_schedule_request`) at scale?
216. What is the recommended approach for managing Entra ID tenant-level settings (authentication methods, security defaults, cross-tenant access) using Terraform?
217. How do you handle Terraform state management for Entra ID resources that contain sensitive data such as client secrets or certificate thumbprints?
218. How do you implement Terraform modules for reusable Entra ID patterns such as "application with service principal and federated credential"?
219. What are the limitations of the Terraform AzureAD provider compared to the Microsoft Graph API, and how do you handle unsupported resources using the `azapi` provider?
220. How do you implement a GitOps workflow for Entra ID configuration management using Terraform, including policy-as-code for Conditional Access and RBAC?

---

*Questions cover Microsoft Entra ID (Azure AD) for senior DevOps, SRE, Platform Engineering, and Cloud Security roles.*
