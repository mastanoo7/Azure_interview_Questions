# Azure Networking Checklist

> A comprehensive reference checklist for Azure network design, deployment, and troubleshooting in enterprise environments.

---

## VNet Design Checklist

### Address Space Planning
- [ ] Define non-overlapping RFC 1918 address spaces for all VNets
- [ ] Reserve address space for future growth (at least 2x current requirement)
- [ ] Document IP address allocation plan across all subscriptions
- [ ] Avoid address space conflicts with on-premises networks
- [ ] Plan subnet sizing with Azure reserved IPs in mind (5 IPs per subnet)
- [ ] Allocate dedicated subnets for: AKS, Application Gateway, Azure Firewall, Bastion, Private Endpoints
- [ ] Ensure AKS subnet is large enough for Azure CNI IP allocation
- [ ] Plan for dual-stack (IPv4/IPv6) if required

### Hub-Spoke Topology
- [ ] Design centralized hub VNet for shared services (Firewall, DNS, VPN/ExpressRoute)
- [ ] Define spoke VNets per workload/environment/business unit
- [ ] Configure VNet peering between hub and all spokes
- [ ] Verify transitive routing is handled via hub (Azure Firewall or NVA)
- [ ] Configure UDRs in spoke subnets to route traffic through hub firewall
- [ ] Verify BGP route propagation settings on route tables
- [ ] Document all VNet peering relationships

---

## Network Security Group (NSG) Checklist

### NSG Design
- [ ] Apply NSGs at subnet level (not just NIC level)
- [ ] Document all NSG rules with business justification
- [ ] Use Application Security Groups (ASGs) for logical grouping
- [ ] Implement deny-all default rules with explicit allow rules
- [ ] Allow AzureLoadBalancer service tag for health probes
- [ ] Allow AzureMonitor service tag for monitoring traffic
- [ ] Configure NSG flow logs for all production NSGs
- [ ] Send NSG flow logs to Log Analytics workspace
- [ ] Review and audit NSG rules quarterly

### AKS-Specific NSG Rules
- [ ] Allow AKS control plane communication (port 443, 10250)
- [ ] Allow kubelet communication between nodes
- [ ] Allow CoreDNS traffic (UDP/TCP 53)
- [ ] Allow Azure CNI traffic between pods
- [ ] Allow health probe traffic from AzureLoadBalancer
- [ ] Configure egress rules for AKS node pool outbound traffic

---

## Azure Firewall Checklist

### Firewall Configuration
- [ ] Deploy Azure Firewall in hub VNet with dedicated subnet (/26 minimum)
- [ ] Configure Firewall Policy (not classic rules)
- [ ] Enable DNS proxy on Azure Firewall
- [ ] Configure threat intelligence in Alert and Deny mode
- [ ] Enable IDPS (Intrusion Detection and Prevention) in Premium tier
- [ ] Configure TLS inspection for outbound HTTPS (Premium tier)
- [ ] Create application rules for allowed FQDNs
- [ ] Create network rules for IP-based traffic
- [ ] Configure DNAT rules for inbound traffic
- [ ] Enable diagnostic logs and send to Log Analytics
- [ ] Configure alerts for high threat intelligence hits

### AKS Egress via Azure Firewall
- [ ] Configure UDR in AKS subnet to route 0.0.0.0/0 to Firewall
- [ ] Allow AKS required FQDNs (mcr.microsoft.com, *.azmk8s.io, etc.)
- [ ] Allow Azure Monitor FQDNs for Container Insights
- [ ] Allow ACR FQDN for image pulls
- [ ] Allow Key Vault FQDN for secret access
- [ ] Allow NTP servers for time synchronization
- [ ] Test egress connectivity after firewall rule changes

---

## Private Endpoint Checklist

### Private Endpoint Configuration
- [ ] Create private endpoint in appropriate subnet
- [ ] Disable network policies on private endpoint subnet if required
- [ ] Create private DNS zone for the service (e.g., privatelink.blob.core.windows.net)
- [ ] Link private DNS zone to all VNets that need resolution
- [ ] Verify DNS resolution returns private IP (not public IP)
- [ ] Test connectivity from AKS pods to private endpoint
- [ ] Configure NSG rules to allow traffic to private endpoint subnet
- [ ] Disable public network access on the target service
- [ ] Document all private endpoints and their DNS zones

### Private DNS Zone Management
- [ ] Create centralized private DNS zones in hub subscription
- [ ] Link private DNS zones to all spoke VNets
- [ ] Configure Azure DNS private resolver for hybrid DNS
- [ ] Verify on-premises DNS can resolve Azure private DNS zones
- [ ] Automate private DNS record creation for new private endpoints

---

## VPN Gateway Checklist

### Site-to-Site VPN
- [ ] Select appropriate VPN Gateway SKU for throughput requirements
- [ ] Configure active-active VPN Gateway for high availability
- [ ] Configure BGP for dynamic routing
- [ ] Verify IKE/IPsec policy compatibility with on-premises device
- [ ] Configure local network gateway with correct on-premises prefixes
- [ ] Test connectivity and measure latency
- [ ] Configure monitoring and alerts for VPN tunnel status
- [ ] Document VPN configuration for DR purposes

### ExpressRoute
- [ ] Select appropriate ExpressRoute circuit SKU and bandwidth
- [ ] Configure redundant BGP sessions (primary and secondary)
- [ ] Configure route filters for Microsoft peering
- [ ] Verify BGP route advertisement from on-premises
- [ ] Configure ExpressRoute Global Reach for multi-region connectivity
- [ ] Monitor circuit utilization and set up alerts
- [ ] Plan for ExpressRoute failover to VPN

---

## DNS Checklist

### Azure DNS Configuration
- [ ] Create public DNS zones for external-facing domains
- [ ] Create private DNS zones for internal service resolution
- [ ] Configure DNS zone delegation for subdomains
- [ ] Configure alias records for Azure services (Traffic Manager, Front Door)
- [ ] Set appropriate TTL values for records
- [ ] Enable DNS query logging for audit purposes

### Hybrid DNS
- [ ] Deploy Azure DNS private resolver in hub VNet
- [ ] Configure inbound endpoint for on-premises DNS forwarding
- [ ] Configure outbound endpoint for Azure-to-on-premises forwarding
- [ ] Create DNS forwarding rules for on-premises domains
- [ ] Test bidirectional DNS resolution
- [ ] Configure CoreDNS in AKS for custom DNS forwarding

---

## Load Balancer Checklist

### Azure Load Balancer
- [ ] Use Standard SKU (not Basic) for production workloads
- [ ] Configure zone-redundant frontend IP
- [ ] Configure health probes with appropriate intervals and thresholds
- [ ] Configure connection draining for graceful backend removal
- [ ] Monitor SNAT port utilization and configure outbound rules
- [ ] Enable diagnostic logs

### Application Gateway
- [ ] Use v2 SKU with autoscaling
- [ ] Enable WAF in Prevention mode for internet-facing applications
- [ ] Configure custom health probes
- [ ] Configure SSL policy with minimum TLS 1.2
- [ ] Use Key Vault for certificate management
- [ ] Enable diagnostic logs and WAF logs
- [ ] Configure alerts for backend health failures

---

## Network Monitoring Checklist

### Azure Network Watcher
- [ ] Enable Network Watcher in all regions
- [ ] Enable NSG flow logs for all production NSGs
- [ ] Configure Connection Monitor for critical connectivity paths
- [ ] Use IP Flow Verify for NSG rule troubleshooting
- [ ] Use Next Hop for route troubleshooting
- [ ] Use Packet Capture for deep network analysis
- [ ] Configure topology view for network documentation

### Monitoring and Alerting
- [ ] Configure alerts for VPN tunnel disconnections
- [ ] Configure alerts for ExpressRoute circuit degradation
- [ ] Configure alerts for Azure Firewall threat intelligence hits
- [ ] Configure alerts for NSG flow log anomalies
- [ ] Monitor network bandwidth utilization
- [ ] Configure alerts for DDoS attack detection
- [ ] Monitor private endpoint connectivity health

---

## Security Checklist

### Network Security
- [ ] Enable Azure DDoS Standard protection for public-facing VNets
- [ ] Implement Just-in-Time VM access via Defender for Cloud
- [ ] Disable RDP/SSH direct access from internet
- [ ] Use Azure Bastion for VM management access
- [ ] Implement network micro-segmentation using NSGs and ASGs
- [ ] Enable Azure Firewall Premium with IDPS for advanced threat protection
- [ ] Regularly audit NSG rules and remove unused rules
- [ ] Implement network-level compliance using Azure Policy

### Zero Trust Networking
- [ ] Disable public access for all PaaS services
- [ ] Use private endpoints for all Azure PaaS services
- [ ] Implement identity-based access controls alongside network controls
- [ ] Enable conditional access policies for network-based access
- [ ] Implement microsegmentation between application tiers
- [ ] Monitor and alert on lateral movement attempts

---

## Connectivity Testing Commands

```bash
# Test connectivity between two Azure resources
az network watcher test-connectivity \
  --source-resource <vm-id> \
  --dest-address <target-ip> \
  --dest-port 443

# Verify IP flow (NSG check)
az network watcher test-ip-flow \
  --vm <vm-name> \
  --direction Inbound \
  --protocol TCP \
  --local <local-ip>:<port> \
  --remote <remote-ip>:<port>

# Check next hop for routing
az network watcher show-next-hop \
  --vm <vm-name> \
  --source-ip <source-ip> \
  --dest-ip <dest-ip>

# Test DNS resolution from AKS pod
kubectl exec -it <pod> -- nslookup <hostname>
kubectl exec -it <pod> -- curl -v https://<private-endpoint-fqdn>

# Check effective routes on a NIC
az network nic show-effective-route-table \
  --resource-group <rg> \
  --name <nic-name>

# Check effective NSG rules on a NIC
az network nic list-effective-nsg \
  --resource-group <rg> \
  --name <nic-name>
```
