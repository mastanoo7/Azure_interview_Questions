# Azure Application Gateway Interview Questions

---

## Beginner Questions

1. What is Azure Application Gateway and how does it differ from Azure Load Balancer?
2. What OSI layer does Azure Application Gateway operate at?
3. What are the two SKUs of Azure Application Gateway and how do they differ?
4. What is a listener in Azure Application Gateway?
5. What is a backend pool in Azure Application Gateway?
6. What is a backend HTTP setting in Azure Application Gateway?
7. What is a routing rule in Azure Application Gateway?
8. What is the difference between basic routing and path-based routing in Application Gateway?
9. What is the Web Application Firewall (WAF) in Azure Application Gateway?
10. What is the difference between WAF v1 and WAF v2?
11. What is SSL termination in Azure Application Gateway?
12. What is end-to-end SSL in Azure Application Gateway?
13. What is a health probe in Azure Application Gateway?
14. What is URL path-based routing in Azure Application Gateway?
15. What is multi-site hosting in Azure Application Gateway?
16. What is HTTP to HTTPS redirection in Azure Application Gateway?
17. What is cookie-based session affinity in Azure Application Gateway?
18. What is the difference between Application Gateway v1 and v2?
19. What is autoscaling in Application Gateway v2?
20. What is the minimum subnet size required for Application Gateway?

---

## Intermediate Questions

1. How does Azure Application Gateway implement SSL offloading?
2. How do you configure end-to-end TLS encryption in Application Gateway?
3. How do you configure custom health probes in Application Gateway?
4. What is the difference between basic and custom health probes?
5. How do you configure URL rewrite rules in Application Gateway?
6. How do you configure HTTP header manipulation in Application Gateway?
7. What is the Application Gateway Ingress Controller (AGIC) for AKS?
8. How does AGIC differ from the NGINX ingress controller in AKS?
9. How do you configure WAF policies in Application Gateway?
10. What is the difference between Detection mode and Prevention mode in WAF?
11. How do you configure WAF custom rules?
12. What are OWASP Core Rule Sets (CRS) and how are they used in WAF?
13. How do you configure Application Gateway with Azure Key Vault for certificate management?
14. How do you configure multi-site hosting with multiple SSL certificates?
15. How do you configure connection draining in Application Gateway?
16. What is the difference between zone-redundant and non-zone-redundant Application Gateway?
17. How do you configure Application Gateway with a private frontend IP?
18. How do you configure Application Gateway for WebSocket traffic?
19. What is the Application Gateway rewrite rule set and how is it structured?
20. How do you configure Application Gateway to route traffic based on HTTP headers?

---

## Advanced Questions

1. How does Application Gateway v2 implement autoscaling and what are the scaling triggers?
2. What is the difference between Application Gateway and Azure Front Door for global load balancing?
3. How does Application Gateway WAF implement bot protection?
4. What is the Application Gateway Private Link feature and how does it work?
5. How does Application Gateway handle WebSocket and HTTP/2 protocols?
6. What are the performance limits of Application Gateway v2?
7. How does Application Gateway implement mutual TLS (mTLS) authentication?
8. What is the difference between Application Gateway WAF and Azure Front Door WAF?
9. How does Application Gateway integrate with Azure Sentinel for security monitoring?
10. What is the Application Gateway ingress controller architecture in AKS?
11. How does Application Gateway handle large file uploads and streaming?
12. What is the impact of enabling WAF on Application Gateway latency?
13. How does Application Gateway implement connection multiplexing?
14. What are the TLS policy options in Application Gateway and how do you choose?
15. How does Application Gateway handle backend certificate validation?

---

## Scenario-Based Questions

1. Your AKS cluster needs path-based routing where `/api` goes to one service and `/web` goes to another, with WAF protection. How do you configure Application Gateway?
2. A WAF rule is blocking legitimate traffic from a specific user agent. How do you create an exclusion without disabling the rule?
3. You need to implement SSL passthrough for a backend that requires client certificate authentication. How do you configure Application Gateway?
4. Your Application Gateway is experiencing high latency due to backend health probe failures. How do you diagnose and optimize?
5. You need to implement a blue-green deployment using Application Gateway with gradual traffic shifting. How do you configure this?
6. A compliance requirement mandates TLS 1.2 minimum for all connections. How do you enforce this in Application Gateway?
7. You need to implement rate limiting for an API endpoint using Application Gateway WAF. How do you configure this?
8. Your Application Gateway needs to route traffic to backends in different VNets. How do you configure this?
9. You need to implement geographic-based routing using Application Gateway. What are the limitations and alternatives?
10. Your Application Gateway WAF is generating excessive false positives for a specific application. How do you tune the WAF policy?

---

## Troubleshooting Questions

1. Application Gateway returns 502 Bad Gateway errors. What are the possible causes and how do you diagnose?
2. WAF is blocking requests that should be allowed. How do you identify the blocking rule and create an exclusion?
3. Backend health probes are failing despite the backend being healthy. How do you diagnose?
4. SSL certificate errors are occurring for HTTPS listeners. How do you troubleshoot?
5. Application Gateway autoscaling is not triggering during traffic spikes. How do you investigate?
6. AGIC is not syncing Application Gateway configuration with AKS ingress resources. How do you troubleshoot?
7. Application Gateway is not distributing traffic evenly across backend pool members. How do you diagnose?
8. URL rewrite rules are not working as expected. How do you debug?
9. Application Gateway health probe is marking all backends as unhealthy after a configuration change. How do you recover?
10. Connection draining is not completing within the expected timeout. How do you investigate?

---

## Production Incident Questions

1. Application Gateway WAF goes into detection mode unexpectedly, allowing malicious traffic through. How do you respond?
2. Application Gateway certificate expires, causing all HTTPS traffic to fail. What is your incident response?
3. A WAF rule update blocks all traffic to a production application. How do you recover?
4. Application Gateway autoscaling fails to scale out during a traffic surge, causing service degradation. How do you respond?
5. AGIC misconfiguration causes all AKS ingress routes to be removed from Application Gateway. How do you recover?
6. Application Gateway backend pool becomes empty due to a failed deployment, causing 502 errors. How do you respond?
7. A DDoS attack bypasses WAF and saturates Application Gateway capacity. What is your incident response?
8. Application Gateway private link configuration change causes connectivity failures for internal clients. How do you recover?
9. SSL certificate rotation in Key Vault causes Application Gateway to serve the old certificate. How do you resolve?
10. Application Gateway configuration drift between environments causes production-only failures. How do you detect and remediate?

---

## Architecture Design Questions

1. How do you design Application Gateway architecture for a multi-region active-active application?
2. How do you architect Application Gateway WAF for a large e-commerce platform?
3. How do you design the Application Gateway integration with AKS for a microservices platform?
4. How do you architect Application Gateway for a zero-trust security model?
5. How do you design Application Gateway for a multi-tenant SaaS platform with per-tenant WAF policies?
6. How do you architect Application Gateway for compliance with PCI-DSS requirements?
7. How do you design the certificate management strategy for Application Gateway at scale?
8. How do you architect Application Gateway for a hybrid cloud scenario?
9. How do you design Application Gateway for high availability with zone redundancy?
10. How do you architect the WAF policy hierarchy for an enterprise with multiple applications?

---

## Security Questions

1. How do you implement WAF custom rules to block specific attack patterns?
2. How do you configure Application Gateway to enforce minimum TLS version?
3. How do you implement mutual TLS authentication in Application Gateway?
4. How do you secure Application Gateway management using RBAC?
5. How do you audit Application Gateway WAF logs for security analysis?
6. How do you configure Application Gateway to prevent HTTP request smuggling?
7. How do you implement IP allowlisting using Application Gateway WAF?
8. How do you configure Application Gateway to strip sensitive headers from responses?
9. How do you integrate Application Gateway WAF with Azure Sentinel?
10. How do you implement bot protection using Application Gateway WAF?

---

## Cost Optimization Questions

1. What are the cost components of Azure Application Gateway v2?
2. How do you optimize Application Gateway costs using autoscaling minimum instance count?
3. What is the cost difference between Application Gateway with and without WAF?
4. How do you optimize Application Gateway costs for a dev/test environment?
5. How do you monitor and alert on Application Gateway capacity unit consumption?
6. What is the cost impact of enabling zone redundancy in Application Gateway?
7. How do you optimize Application Gateway costs for a multi-site hosting scenario?
8. What are the cost implications of using Application Gateway vs Azure Front Door?
9. How do you right-size Application Gateway for your workload?
10. How do you use Azure Cost Management to track Application Gateway spending?

---

## Hands-On Practical Questions

1. Write the Azure CLI command to create an Application Gateway v2 with WAF enabled.
2. How do you configure path-based routing rules in Application Gateway using Azure CLI?
3. How do you add a backend pool with multiple IP addresses to Application Gateway?
4. How do you configure a custom health probe for an Application Gateway backend?
5. How do you create a WAF exclusion rule for a specific request header?
6. How do you configure URL rewrite rules in Application Gateway using Azure CLI?
7. How do you configure Application Gateway to use a certificate from Key Vault?
8. How do you enable diagnostic logs for Application Gateway?
9. How do you configure AGIC for AKS using Helm?
10. How do you test Application Gateway WAF rules using a curl command?

---

## CI/CD Questions

1. How do you manage Application Gateway configuration as code using Terraform?
2. How do you implement automated WAF rule testing in a CI/CD pipeline?
3. How do you automate certificate rotation for Application Gateway in a CI/CD pipeline?
4. How do you implement Application Gateway configuration validation before deployment?
5. How do you manage AGIC configuration for AKS in a GitOps workflow?
6. How do you implement blue-green deployments using Application Gateway in a CI/CD pipeline?
7. How do you automate WAF policy updates across multiple Application Gateway instances?
8. How do you implement Application Gateway health check validation in a deployment pipeline?
9. How do you manage Application Gateway SSL policies as code?
10. How do you implement Application Gateway configuration drift detection?

---

## Monitoring & Observability Questions

1. What metrics does Application Gateway expose through Azure Monitor?
2. How do you monitor Application Gateway WAF blocked requests?
3. How do you set up alerts for Application Gateway backend health?
4. How do you monitor Application Gateway capacity unit consumption?
5. How do you use Application Gateway access logs for traffic analysis?
6. How do you monitor Application Gateway latency and response times?
7. How do you set up alerts for Application Gateway SSL certificate expiry?
8. How do you monitor WAF rule hit counts and false positive rates?
9. How do you implement end-to-end tracing through Application Gateway?
10. How do you set up a dashboard for Application Gateway operational health?

---

## Networking Questions

1. What are the subnet requirements for Application Gateway deployment?
2. How does Application Gateway handle backend connectivity across VNet peering?
3. What is the difference between Application Gateway public and private frontend configurations?
4. How does Application Gateway implement connection pooling to backends?
5. How does Application Gateway handle IPv6 traffic?
6. What NSG rules are required for Application Gateway to function correctly?
7. How does Application Gateway integrate with Azure Private Link?
8. What are the network bandwidth limits for Application Gateway v2?
9. How does Application Gateway handle long-lived connections like WebSockets?
10. How does Application Gateway interact with Azure DDoS Protection?

---

## Terraform/IaC Questions

1. How do you provision an Application Gateway v2 with WAF using Terraform?
2. How do you manage Application Gateway routing rules and backend pools using Terraform?
3. How do you configure Application Gateway WAF policies using Terraform?
4. How do you manage Application Gateway SSL certificates from Key Vault using Terraform?
5. How do you implement Application Gateway autoscaling configuration using Terraform?
