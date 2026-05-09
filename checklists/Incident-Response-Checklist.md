# Incident Response Checklist

> A structured incident response playbook for Azure DevOps and SRE teams managing production environments.

---

## Incident Severity Definitions

| Severity | Description | Response Time | Example |
|----------|-------------|---------------|---------|
| SEV0 | Complete service outage affecting all users | Immediate | Production AKS cluster down |
| SEV1 | Major functionality impaired, significant user impact | 15 minutes | API error rate > 50% |
| SEV2 | Partial degradation, workaround available | 30 minutes | Latency degraded by 3x |
| SEV3 | Minor issue, minimal user impact | 2 hours | Non-critical feature unavailable |
| SEV4 | Cosmetic or low-impact issue | Next business day | Dashboard display issue |

---

## Phase 1 — Detection & Declaration

### Initial Detection
- [ ] Alert fires in PagerDuty/monitoring system
- [ ] On-call engineer acknowledges alert within SLA
- [ ] Verify alert is not a false positive
- [ ] Check Azure Service Health for platform-level issues
- [ ] Check recent deployments in the last 2 hours
- [ ] Assess initial scope and user impact
- [ ] Declare incident severity level

### Incident Declaration
- [ ] Create incident ticket in ITSM system (ServiceNow/Jira)
- [ ] Open incident communication channel (Slack/Teams bridge)
- [ ] Notify incident commander (for SEV0/SEV1)
- [ ] Page additional responders based on severity
- [ ] Set up incident bridge call for SEV0/SEV1
- [ ] Post initial status update to status page
- [ ] Notify stakeholders per escalation matrix

---

## Phase 2 — Initial Triage

### Scope Assessment
- [ ] Identify affected services and components
- [ ] Identify affected regions and availability zones
- [ ] Estimate number of affected users/customers
- [ ] Identify business impact (revenue, SLA breach risk)
- [ ] Check if incident is expanding or contained
- [ ] Identify if data loss or security breach is involved

### Quick Diagnostics
- [ ] Check Azure Monitor dashboards for anomalies
- [ ] Check Grafana SLO dashboards for affected services
- [ ] Check error rates and latency in Application Insights
- [ ] Check AKS cluster health: `kubectl get nodes && kubectl get pods --all-namespaces | grep -v Running`
- [ ] Check recent Azure Activity Log for configuration changes
- [ ] Check Azure Service Health for regional issues
- [ ] Check recent CI/CD deployments
- [ ] Check infrastructure changes (Terraform, Azure Policy)

---

## Phase 3 — Investigation

### Root Cause Investigation
- [ ] Assign investigation lead (separate from incident commander)
- [ ] Establish timeline of events
- [ ] Correlate metrics, logs, and traces around incident start time
- [ ] Check Log Analytics for error patterns: query `ContainerLog` and `AppExceptions`
- [ ] Check Prometheus metrics for anomalies before incident
- [ ] Check distributed traces for failing request paths
- [ ] Review recent code deployments and configuration changes
- [ ] Check for infrastructure drift using Terraform state
- [ ] Check Azure resource health for affected resources
- [ ] Check network connectivity using Network Watcher

### AKS-Specific Investigation
- [ ] Check cluster events: `kubectl get events --all-namespaces --sort-by='.lastTimestamp'`
- [ ] Check pod status: `kubectl get pods --all-namespaces | grep -v Running`
- [ ] Check node status: `kubectl get nodes`
- [ ] Check recent deployments: `kubectl rollout history deployment/<name>`
- [ ] Check HPA status: `kubectl get hpa --all-namespaces`
- [ ] Check cluster autoscaler logs
- [ ] Check ingress controller logs
- [ ] Check CoreDNS logs for DNS issues

### Database/Storage Investigation
- [ ] Check database connection pool utilization
- [ ] Check database query performance metrics
- [ ] Check storage account availability metrics
- [ ] Check Service Bus queue depth and DLQ
- [ ] Check Key Vault access logs for authentication failures

---

## Phase 4 — Mitigation

### Immediate Mitigation Options
- [ ] **Rollback deployment**: `kubectl rollout undo deployment/<name>`
- [ ] **Scale out**: Increase replica count or node pool size
- [ ] **Feature flag**: Disable problematic feature via feature flag
- [ ] **Traffic diversion**: Update DNS or Traffic Manager to route away from affected region
- [ ] **Circuit breaker**: Enable circuit breaker to prevent cascade failures
- [ ] **Restart pods**: `kubectl rollout restart deployment/<name>`
- [ ] **Drain node**: `kubectl drain <node> --ignore-daemonsets`
- [ ] **Increase resource limits**: Temporarily increase CPU/memory limits
- [ ] **Disable non-critical workloads**: Free up resources for critical services
- [ ] **Enable maintenance mode**: Serve static maintenance page

### Communication During Mitigation
- [ ] Post update to incident channel every 15-30 minutes
- [ ] Update status page with current status and ETA
- [ ] Notify affected customers if SLA breach is imminent
- [ ] Keep stakeholders informed of progress
- [ ] Document all actions taken with timestamps

---

## Phase 5 — Resolution

### Verification
- [ ] Verify error rate has returned to normal
- [ ] Verify latency has returned to normal
- [ ] Verify all affected services are healthy
- [ ] Verify SLO compliance is recovering
- [ ] Run smoke tests against affected functionality
- [ ] Verify no data loss or corruption occurred
- [ ] Verify monitoring and alerting is functioning correctly
- [ ] Confirm with affected users/teams that service is restored

### Incident Closure
- [ ] Declare incident resolved
- [ ] Post resolution update to status page
- [ ] Send resolution notification to stakeholders
- [ ] Close incident ticket with resolution details
- [ ] Schedule post-incident review (within 48 hours for SEV0/SEV1)
- [ ] Document incident timeline and resolution in ticket

---

## Phase 6 — Post-Incident Review (PIR)

### PIR Preparation
- [ ] Gather timeline of events from monitoring data
- [ ] Collect all actions taken during incident
- [ ] Calculate incident metrics (MTTD, MTTR, user impact)
- [ ] Identify contributing factors (not blame)
- [ ] Prepare PIR document using blameless format

### PIR Meeting Agenda
- [ ] Review incident timeline
- [ ] Identify root cause(s)
- [ ] Identify contributing factors
- [ ] Review detection effectiveness (was alert timely?)
- [ ] Review response effectiveness (was response appropriate?)
- [ ] Identify what went well
- [ ] Identify what could be improved
- [ ] Define action items with owners and due dates

### PIR Action Items
- [ ] Fix root cause (if not already done)
- [ ] Improve monitoring/alerting to detect earlier
- [ ] Update runbooks with new diagnostic steps
- [ ] Implement automated remediation if applicable
- [ ] Update incident response procedures
- [ ] Share learnings with broader team
- [ ] Track action items to completion

---

## Incident Metrics to Track

### Key Metrics
- **MTTD** (Mean Time to Detect): Time from incident start to alert
- **MTTA** (Mean Time to Acknowledge): Time from alert to acknowledgment
- **MTTI** (Mean Time to Investigate): Time from acknowledgment to root cause
- **MTTR** (Mean Time to Resolve): Time from incident start to resolution
- **MTTF** (Mean Time to Failure): Average time between incidents
- **Error Budget Consumed**: Percentage of monthly error budget consumed

### SLA Tracking
- [ ] Track incidents that breach SLA commitments
- [ ] Calculate monthly availability percentage
- [ ] Track error budget consumption rate
- [ ] Report incident metrics to leadership monthly

---

## Communication Templates

### Initial Incident Notification
```
INCIDENT DECLARED - SEV[X]
Service: [Service Name]
Impact: [Description of user impact]
Status: Investigating
Next Update: [Time]
Incident Commander: [Name]
Bridge: [Link]
```

### Status Update
```
INCIDENT UPDATE - SEV[X] - [Service Name]
Status: [Investigating/Mitigating/Monitoring]
Current Impact: [Description]
Actions Taken: [List of actions]
Next Steps: [What is being done]
ETA: [Estimated resolution time or "Unknown"]
Next Update: [Time]
```

### Resolution Notification
```
INCIDENT RESOLVED - SEV[X] - [Service Name]
Resolution Time: [Time]
Duration: [Total duration]
Root Cause: [Brief description]
Resolution: [What was done to fix it]
PIR Scheduled: [Date/Time]
```

---

## Runbook Index

| Scenario | Runbook |
|----------|---------|
| AKS cluster API server unreachable | AKS-001 |
| AKS pod CrashLoopBackOff | AKS-002 |
| AKS node NotReady | AKS-003 |
| Application Gateway 502 errors | AGW-001 |
| Key Vault access failures | KV-001 |
| Service Bus message processing stopped | SB-001 |
| Azure Storage unavailable | STG-001 |
| DNS resolution failures | DNS-001 |
| Certificate expiry | CERT-001 |
| Database connection pool exhaustion | DB-001 |

---

## Emergency Contacts

| Role | Contact Method |
|------|---------------|
| Incident Commander | PagerDuty escalation policy |
| Azure Support | Azure Portal support ticket (Severity A for SEV0) |
| Security Team | Security incident hotline |
| Management Escalation | Defined escalation matrix |
| Customer Communications | Customer success team |
