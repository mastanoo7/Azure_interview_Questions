# Azure Virtual Network (VNet) Interview Questions

---

## Beginner Questions

1. What is an Azure Virtual Network (VNet) and what problem does it solve?
2. What is an address space in a VNet and how do you choose one?
3. What is a subnet and how does it relate to a VNet?
4. What is the difference between a public IP address and a private IP address in Azure?
5. What is a Network Security Group (NSG) and how does it work?
6. What is the difference between inbound and outbound NSG rules?
7. What is VNet peering and when would you use it?
8. What is a route table and how does it affect traffic in a VNet?
9. What is a service endpoint and how does it differ from a private endpoint?
10. What is Azure DNS and how does it integrate with VNets?
11. What is the default DNS resolution behavior in an Azure VNet?
12. What is a Network Interface Card (NIC) in Azure?
13. What is the difference between static and dynamic IP address assignment in Azure?
14. What is a VPN Gateway and when would you use it?
15. What is Azure ExpressRoute and how does it differ from VPN Gateway?
16. What is a User Defined Route (UDR) and when would you use one?
17. What is the purpose of the AzureLoadBalancer service tag in NSG rules?
18. What is a bastion host and why is it used in Azure?
19. What is the difference between VNet peering and VPN Gateway for VNet-to-VNet connectivity?
20. What are the reserved IP addresses in every Azure subnet?

---

## Intermediate Questions

1. How does VNet peering work and what are its limitations?
2. What is global VNet peering and how does it differ from regional peering?
3. How do you configure transitive routing in Azure VNets?
4. What is a hub-spoke network topology and why is it commonly used in Azure?
5. How do you configure forced tunneling in Azure?
6. What is Azure Firewall and how does it differ from NSGs?
7. How do you configure Azure Firewall in a hub-spoke topology?
8. What is the difference between application rules, network rules, and DNAT rules in Azure Firewall?
9. How do you configure service endpoints for Azure Storage in a VNet?
10. What is a private endpoint and how does it work at the network level?
11. How does private DNS zone integration work with private endpoints?
12. What is the difference between VNet integration for App Service and private endpoints?
13. How do you configure BGP route propagation in Azure route tables?
14. What is the difference between a site-to-site VPN and a point-to-site VPN?
15. How do you configure VNet-to-VNet connectivity using VPN Gateway?
16. What is the Azure Virtual WAN and how does it simplify network management?
17. How do you configure network flow logs for NSGs?
18. What is Azure Network Watcher and what tools does it provide?
19. How do you configure DDoS protection for a VNet?
20. What is the difference between Basic DDoS protection and Standard DDoS protection?

---

## Advanced Questions

1. How does Azure implement software-defined networking (SDN) for VNets?
2. What is the Azure network fabric and how does it handle packet routing?
3. How does accelerated networking work and what are the prerequisites?
4. What is the difference between Azure Firewall Standard and Azure Firewall Premium?
5. How does Azure Firewall Premium implement TLS inspection?
6. What is the Azure Firewall Policy and how does it differ from classic Firewall rules?
7. How do you implement a zero-trust network architecture in Azure?
8. What is the difference between network virtual appliances (NVAs) and Azure Firewall?
9. How do you implement asymmetric routing prevention in Azure?
10. What is the Azure Route Server and how does it simplify NVA integration?
11. How does Azure implement BGP for dynamic routing with ExpressRoute?
12. What is ExpressRoute Global Reach and when would you use it?
13. How do you implement high availability for VPN Gateway?
14. What is the difference between active-active and active-passive VPN Gateway configurations?
15. How does Azure implement microsegmentation using NSGs and ASGs?

---

## Scenario-Based Questions

1. Your organization needs to connect 50 Azure VNets across 5 regions with centralized security inspection. How do you architect this?
2. An application in Azure needs to access an on-premises database securely without exposing traffic to the internet. How do you design the connectivity?
3. You need to implement network segmentation for a PCI-DSS compliant environment in Azure. How do you design the VNet architecture?
4. A hub-spoke topology is experiencing routing issues where spoke VNets cannot communicate with each other. How do you diagnose and resolve this?
5. Your organization is migrating from on-premises to Azure and needs to maintain connectivity during the migration. How do you design the hybrid network?
6. An AKS cluster needs to communicate with an on-premises SQL Server without traversing the public internet. How do you design the network path?
7. You need to implement a DMZ in Azure for internet-facing applications. How do you design the network architecture?
8. A compliance requirement mandates that all traffic between Azure services must stay within the Microsoft backbone. How do you implement this?
9. Your organization needs to implement network-level isolation between development, staging, and production environments in Azure. How do you design this?
10. You need to implement a multi-region active-active network architecture with automatic failover. How do you design this?

---

## Troubleshooting Questions

1. Two VMs in peered VNets cannot communicate. How do you diagnose the connectivity issue?
2. An Azure VM cannot reach the internet despite having a public IP. How do you troubleshoot?
3. NSG rules appear correct but traffic is still being blocked. How do you diagnose the issue?
4. A private endpoint is configured but DNS resolution is returning the public IP. How do you troubleshoot?
5. VPN Gateway connectivity drops intermittently. How do you diagnose the root cause?
6. An application cannot reach an Azure service endpoint despite the service endpoint being configured. How do you troubleshoot?
7. Route table changes cause traffic to be blackholed. How do you diagnose and recover?
8. Azure Firewall is blocking traffic that should be allowed by policy. How do you troubleshoot?
9. VNet peering shows as connected but traffic is not flowing. How do you diagnose?
10. ExpressRoute circuit shows as connected but BGP sessions are not establishing. How do you troubleshoot?

---

## Production Incident Questions

1. A misconfigured NSG rule blocks all inbound traffic to a production application. How do you respond and recover?
2. A VNet address space conflict causes routing failures after a VNet peering is established. How do you resolve this?
3. Azure Firewall goes down causing all internet-bound traffic from the hub-spoke to fail. What is your incident response?
4. A route table change causes a routing loop that takes down network connectivity for an entire subnet. How do you recover?
5. ExpressRoute circuit fails during business hours, cutting off all hybrid connectivity. What is your response?
6. A DDoS attack saturates the network bandwidth of a production VNet. How do you respond?
7. A misconfigured UDR sends all traffic through an NVA that is not provisioned for the load. How do you recover?
8. VNet peering is accidentally deleted between hub and a critical spoke VNet. How do you recover with minimal downtime?
9. A private endpoint DNS configuration change causes widespread service connectivity failures. How do you respond?
10. A subnet is exhausted of IP addresses, preventing new VMs and pods from being deployed. How do you resolve this?

---

## Architecture Design Questions

1. How do you design a hub-spoke network topology for a large enterprise with 20+ business units?
2. How do you design Azure networking for a multi-region active-active application?
3. How do you architect network segmentation for a financial services company with strict compliance requirements?
4. How do you design the network architecture for AKS in a private, enterprise environment?
5. How do you architect hybrid connectivity for a phased migration from on-premises to Azure?
6. How do you design network security for a multi-tier application in Azure?
7. How do you architect Azure networking for a SaaS platform serving multiple enterprise customers?
8. How do you design the network architecture for a zero-trust security model in Azure?
9. How do you architect Azure networking for disaster recovery with automatic failover?
10. How do you design network monitoring and observability for a large Azure environment?

---

## Security Questions

1. How do you implement network micro-segmentation in Azure using NSGs and ASGs?
2. What is the principle of least privilege as applied to Azure network security?
3. How do you implement just-in-time (JIT) VM access in Azure?
4. How do you prevent lateral movement in Azure using network controls?
5. How do you implement network-level encryption for data in transit in Azure?
6. How do you audit NSG rule changes in Azure?
7. How do you implement network threat detection using Azure Network Watcher?
8. How do you secure Azure PaaS services using private endpoints?
9. How do you implement egress filtering for AKS using Azure Firewall?
10. How do you detect and respond to network anomalies in Azure?

---

## Cost Optimization Questions

1. What are the cost components of Azure VNet peering and how do you minimize them?
2. How do you optimize Azure Firewall costs in a hub-spoke topology?
3. What is the cost impact of using private endpoints vs service endpoints?
4. How do you optimize VPN Gateway costs for a hybrid connectivity scenario?
5. How do you reduce ExpressRoute costs while maintaining performance?
6. What are the cost implications of enabling DDoS Standard protection?
7. How do you optimize network egress costs in Azure?
8. How do you use Azure Cost Management to track network-related spending?
9. What is the cost difference between Azure Virtual WAN and a custom hub-spoke topology?
10. How do you optimize NAT Gateway costs for outbound connectivity?

---

## Hands-On Practical Questions

1. Write the Azure CLI command to create a VNet with two subnets.
2. How do you create an NSG rule to allow HTTPS traffic from a specific IP range?
3. Write the Azure CLI command to create a VNet peering between two VNets.
4. How do you use Azure Network Watcher to test connectivity between two VMs?
5. How do you capture network packets on an Azure VM using Network Watcher?
6. Write the Azure CLI command to create a route table and associate it with a subnet.
7. How do you enable NSG flow logs and send them to a Log Analytics workspace?
8. How do you configure a private DNS zone and link it to a VNet?
9. How do you use the IP flow verify tool in Network Watcher?
10. How do you configure Azure Bastion for secure VM access?

---

## CI/CD Questions

1. How do you manage VNet configurations as code using Terraform or Bicep?
2. How do you implement automated NSG rule validation in a CI/CD pipeline?
3. How do you test network connectivity in an automated deployment pipeline?
4. How do you implement network configuration drift detection?
5. How do you automate VNet peering setup in a multi-subscription environment?
6. How do you validate route table configurations in a CI/CD pipeline?
7. How do you implement automated network security compliance checks?
8. How do you manage private DNS zones as code in a CI/CD pipeline?
9. How do you implement network change management with approval gates?
10. How do you automate network topology documentation?

---

## Monitoring & Observability Questions

1. How do you monitor VNet traffic flow using NSG flow logs?
2. What metrics does Azure Monitor provide for VNet components?
3. How do you set up alerts for unusual network traffic patterns?
4. How do you use Azure Network Watcher for network topology visualization?
5. How do you monitor VPN Gateway connectivity and performance?
6. How do you monitor ExpressRoute circuit health and performance?
7. How do you implement network performance monitoring between Azure regions?
8. How do you monitor Azure Firewall logs and metrics?
9. How do you detect and alert on NSG rule changes?
10. How do you monitor private endpoint connectivity health?

---

## Networking Questions

1. How does Azure implement BGP route propagation in VNets?
2. What is the difference between system routes and custom routes in Azure?
3. How does Azure handle ARP resolution in a VNet?
4. What is the Azure backbone network and how does it benefit Azure customers?
5. How does Azure implement network address translation (NAT) for outbound connectivity?
6. What is the difference between Azure NAT Gateway and instance-level public IPs for outbound connectivity?
7. How does Azure implement load balancing at the network layer?
8. What is the difference between TCP and UDP load balancing in Azure?
9. How does Azure handle multicast and broadcast traffic in VNets?
10. What is the maximum transmission unit (MTU) in Azure VNets and how does it affect performance?

---

## Terraform/IaC Questions

1. How do you provision a hub-spoke VNet topology using Terraform?
2. How do you manage NSG rules as code with Terraform and avoid rule conflicts?
3. How do you implement VNet peering in Terraform across multiple subscriptions?
4. How do you manage private DNS zones and VNet links using Terraform?
5. How do you handle Terraform state for large-scale network configurations?
