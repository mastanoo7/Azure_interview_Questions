# AKS Troubleshooting Checklist

> A systematic checklist for diagnosing and resolving Azure Kubernetes Service (AKS) incidents in production environments.

---

## Phase 1 — Initial Triage

### Cluster Health
- [ ] Check cluster API server reachability: `kubectl cluster-info`
- [ ] Check node status: `kubectl get nodes -o wide`
- [ ] Check node conditions: `kubectl describe node <node-name>`
- [ ] Check system pod health: `kubectl get pods -n kube-system`
- [ ] Check AKS cluster status in Azure Portal / CLI: `az aks show -g <rg> -n <cluster>`
- [ ] Check AKS control plane logs in Azure Monitor (kube-apiserver, kube-controller-manager, kube-scheduler)
- [ ] Check cluster events: `kubectl get events --all-namespaces --sort-by='.lastTimestamp'`
- [ ] Check AKS upgrade status and version compatibility

### Pod Health
- [ ] Check pod status: `kubectl get pods -n <namespace> -o wide`
- [ ] Check pod describe for events: `kubectl describe pod <pod-name> -n <namespace>`
- [ ] Check pod logs: `kubectl logs <pod-name> -n <namespace> --previous`
- [ ] Check pod resource usage: `kubectl top pod -n <namespace>`
- [ ] Check pod restart count: `kubectl get pods -n <namespace> | grep -v Running`
- [ ] Check pod conditions and readiness gates

---

## Phase 2 — Node Troubleshooting

### Node NotReady
- [ ] Check node conditions: `kubectl describe node <node-name> | grep -A 10 Conditions`
- [ ] Check node disk pressure: verify `DiskPressure` condition
- [ ] Check node memory pressure: verify `MemoryPressure` condition
- [ ] Check node PID pressure: verify `PIDPressure` condition
- [ ] Check kubelet status on the node via Azure Serial Console
- [ ] Check node pool scaling events in Azure Activity Log
- [ ] Check node image version: `az aks nodepool show`
- [ ] Check if node is cordoned: `kubectl get node <node-name>`
- [ ] Check node pool VM health in Azure Portal
- [ ] Verify NSG rules allow required AKS traffic

### Node Resource Exhaustion
- [ ] Check node CPU utilization: `kubectl top nodes`
- [ ] Check node memory utilization: `kubectl top nodes`
- [ ] Check node disk usage via Container Insights
- [ ] Check for noisy neighbor pods consuming excessive resources
- [ ] Check resource requests vs limits for pods on the node
- [ ] Check for pods without resource limits
- [ ] Check cluster autoscaler logs: `kubectl logs -n kube-system -l app=cluster-autoscaler`

---

## Phase 3 — Pod Troubleshooting

### CrashLoopBackOff
- [ ] Check pod logs: `kubectl logs <pod> -n <ns> --previous`
- [ ] Check pod events: `kubectl describe pod <pod> -n <ns>`
- [ ] Check container exit code and reason
- [ ] Check liveness probe configuration
- [ ] Check resource limits (OOMKilled)
- [ ] Check application startup time vs initialDelaySeconds
- [ ] Check environment variables and secrets mounting
- [ ] Check ConfigMap and Secret existence
- [ ] Check image pull status and ACR connectivity
- [ ] Check init container status

### Pending Pods
- [ ] Check pod events for scheduling failures: `kubectl describe pod <pod>`
- [ ] Check node selector and affinity rules
- [ ] Check node taints and pod tolerations
- [ ] Check resource requests vs available node capacity
- [ ] Check PersistentVolumeClaim binding status
- [ ] Check cluster autoscaler is enabled and functioning
- [ ] Check node pool max count is not reached
- [ ] Check Azure subscription vCPU quota
- [ ] Check pod security admission policies

### OOMKilled
- [ ] Check container memory limit configuration
- [ ] Check actual memory usage vs limit in Container Insights
- [ ] Check for memory leaks in application
- [ ] Check JVM heap settings for Java applications
- [ ] Consider increasing memory limits or implementing VPA
- [ ] Check node memory pressure

---

## Phase 4 — Networking Troubleshooting

### Pod-to-Pod Connectivity
- [ ] Check network policies: `kubectl get networkpolicies -n <namespace>`
- [ ] Test connectivity: `kubectl exec -it <pod> -- curl <service>:<port>`
- [ ] Check service endpoints: `kubectl get endpoints <service> -n <namespace>`
- [ ] Check service selector matches pod labels
- [ ] Check CoreDNS pods are running: `kubectl get pods -n kube-system -l k8s-app=kube-dns`
- [ ] Test DNS resolution: `kubectl exec -it <pod> -- nslookup <service>`
- [ ] Check Azure CNI IP address availability
- [ ] Check NSG rules on AKS subnet

### Ingress Issues
- [ ] Check ingress resource: `kubectl describe ingress <name> -n <namespace>`
- [ ] Check ingress controller pods are running
- [ ] Check ingress controller logs
- [ ] Check backend service and endpoints
- [ ] Check TLS certificate validity
- [ ] Check Application Gateway backend health (if using AGIC)
- [ ] Check WAF rules for blocked requests
- [ ] Check DNS resolution for ingress hostname

### DNS Resolution Failures
- [ ] Check CoreDNS pods: `kubectl get pods -n kube-system -l k8s-app=kube-dns`
- [ ] Check CoreDNS logs: `kubectl logs -n kube-system -l k8s-app=kube-dns`
- [ ] Check CoreDNS ConfigMap: `kubectl get configmap coredns -n kube-system -o yaml`
- [ ] Test DNS from pod: `kubectl exec -it <pod> -- nslookup kubernetes.default`
- [ ] Check CoreDNS resource limits
- [ ] Check ndots configuration in pod spec
- [ ] Check custom DNS server configuration in VNet

---

## Phase 5 — Storage Troubleshooting

### PVC Pending
- [ ] Check PVC status: `kubectl describe pvc <pvc-name> -n <namespace>`
- [ ] Check storage class: `kubectl get storageclass`
- [ ] Check CSI driver pods: `kubectl get pods -n kube-system | grep csi`
- [ ] Check Azure Disk/Files quota and availability
- [ ] Check node affinity for zone-specific storage
- [ ] Check managed identity permissions for storage provisioning
- [ ] Check Azure subscription storage limits

### Volume Mount Failures
- [ ] Check pod events for mount errors
- [ ] Check CSI driver logs
- [ ] Check Key Vault CSI driver for secret sync issues
- [ ] Check Azure Files SMB/NFS connectivity
- [ ] Check storage account firewall rules
- [ ] Check managed identity permissions for storage access

---

## Phase 6 — Authentication & Authorization

### Image Pull Failures
- [ ] Check ACR attachment: `az aks check-acr -g <rg> -n <cluster> --acr <acr>`
- [ ] Check managed identity permissions on ACR
- [ ] Check image name and tag correctness
- [ ] Check ACR firewall rules
- [ ] Check imagePullSecrets if using service principal
- [ ] Check ACR geo-replication status

### RBAC Issues
- [ ] Check service account: `kubectl get serviceaccount -n <namespace>`
- [ ] Check role bindings: `kubectl get rolebindings -n <namespace>`
- [ ] Check cluster role bindings: `kubectl get clusterrolebindings`
- [ ] Test permissions: `kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa>`
- [ ] Check workload identity federation configuration
- [ ] Check Azure RBAC assignments for AKS

---

## Phase 7 — Autoscaling Troubleshooting

### HPA Not Scaling
- [ ] Check HPA status: `kubectl describe hpa <name> -n <namespace>`
- [ ] Check metrics server is running: `kubectl get pods -n kube-system | grep metrics-server`
- [ ] Check resource requests are set on pods
- [ ] Check HPA min/max replica configuration
- [ ] Check custom metrics adapter for custom metric HPA
- [ ] Check KEDA ScaledObject status if using KEDA

### Cluster Autoscaler Not Scaling
- [ ] Check cluster autoscaler logs: `kubectl logs -n kube-system -l app=cluster-autoscaler`
- [ ] Check node pool min/max count configuration
- [ ] Check for pods with PodDisruptionBudgets blocking scale-down
- [ ] Check for pods with local storage blocking scale-down
- [ ] Check Azure subscription vCPU quota
- [ ] Check cluster autoscaler profile settings

---

## Phase 8 — Upgrade Troubleshooting

### Upgrade Failures
- [ ] Check upgrade status: `az aks show -g <rg> -n <cluster> --query provisioningState`
- [ ] Check node pool upgrade status
- [ ] Check for PodDisruptionBudgets blocking node drain
- [ ] Check for pods that cannot be evicted
- [ ] Check node pool surge upgrade settings
- [ ] Check for deprecated API versions in use
- [ ] Check control plane and node pool version compatibility

---

## Phase 9 — Monitoring & Observability

### Container Insights
- [ ] Verify Container Insights is enabled: `az aks show --query addonProfiles.omsagent`
- [ ] Check Azure Monitor Agent pods: `kubectl get pods -n kube-system | grep ama`
- [ ] Check Log Analytics workspace connectivity
- [ ] Verify data collection rules are configured
- [ ] Check Container Insights tables in Log Analytics

### Prometheus/Grafana
- [ ] Check Azure Monitor workspace for Prometheus metrics
- [ ] Verify metrics scraping is configured
- [ ] Check Prometheus Operator pods
- [ ] Verify ServiceMonitor/PodMonitor resources
- [ ] Check Grafana data source connectivity

---

## Phase 10 — Security Troubleshooting

### Policy Violations
- [ ] Check Azure Policy for AKS compliance: `kubectl get constrainttemplate`
- [ ] Check Gatekeeper pods: `kubectl get pods -n gatekeeper-system`
- [ ] Check constraint violations: `kubectl get constraints`
- [ ] Check pod security admission labels on namespaces
- [ ] Check admission webhook configurations

### Workload Identity
- [ ] Check federated identity credential configuration
- [ ] Check service account annotations
- [ ] Check Azure AD application registration
- [ ] Verify managed identity permissions
- [ ] Check token exchange logs

---

## Quick Reference Commands

```bash
# Get all non-running pods
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed

# Get recent events sorted by time
kubectl get events --all-namespaces --sort-by='.lastTimestamp' | tail -50

# Check resource usage
kubectl top nodes && kubectl top pods --all-namespaces

# Check cluster autoscaler activity
kubectl logs -n kube-system -l app=cluster-autoscaler --tail=100

# Check CoreDNS
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50

# Force delete stuck pod
kubectl delete pod <pod-name> -n <namespace> --grace-period=0 --force

# Check AKS cluster credentials
az aks get-credentials -g <rg> -n <cluster> --overwrite-existing

# Check node pool status
az aks nodepool list -g <rg> --cluster-name <cluster> -o table
```
