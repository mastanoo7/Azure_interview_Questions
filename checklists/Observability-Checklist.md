# Observability Checklist

> A comprehensive checklist for implementing enterprise-grade observability across Azure DevOps and SRE environments.

---

## The Three Pillars of Observability

### Metrics
- [ ] Define the four golden signals: Latency, Traffic, Errors, Saturation
- [ ] Implement RED method (Rate, Errors, Duration) for services
- [ ] Implement USE method (Utilization, Saturation, Errors) for infrastructure
- [ ] Configure Azure Managed Prometheus for AKS metrics collection
- [ ] Configure kube-state-metrics for Kubernetes state metrics
- [ ] Configure node-exporter for node-level metrics
- [ ] Define custom application metrics using Prometheus client libraries
- [ ] Implement metric naming conventions across all services
- [ ] Configure metric retention policies
- [ ] Implement metric cardinality governance

### Logs
- [ ] Configure centralized Log Analytics workspace
- [ ] Enable diagnostic settings for all Azure resources
- [ ] Configure Azure Monitor Agent (AMA) for VM log collection
- [ ] Enable Container Insights for AKS log collection
- [ ] Configure application log shipping to Log Analytics
- [ ] Implement structured logging (JSON format) in all applications
- [ ] Define log retention policies per data classification
- [ ] Implement log-based alerting for critical error patterns
- [ ] Configure log data transformation at ingestion
- [ ] Implement log sampling for high-volume, low-value logs

### Traces
- [ ] Implement distributed tracing using OpenTelemetry
- [ ] Configure Application Insights for application tracing
- [ ] Implement trace context propagation across service boundaries
- [ ] Configure sampling rates for distributed traces
- [ ] Implement trace-to-log correlation
- [ ] Configure Grafana Tempo or Azure Monitor for trace visualization
- [ ] Implement trace-based alerting for latency SLOs

---

## SLO/SLI/Error Budget Framework

### SLI Definition
- [ ] Define SLIs for each critical user journey
- [ ] Define availability SLI (successful requests / total requests)
- [ ] Define latency SLI (requests below threshold / total requests)
- [ ] Define error rate SLI (successful requests / total requests)
- [ ] Define throughput SLI for data processing services
- [ ] Document SLI measurement methodology
- [ ] Implement SLI measurement using Prometheus recording rules

### SLO Configuration
- [ ] Set SLO targets based on user expectations and business requirements
- [ ] Define SLO windows (rolling 28-day or calendar month)
- [ ] Configure SLO dashboards in Grafana
- [ ] Implement multi-window, multi-burn-rate alerting
- [ ] Define error budget policies
- [ ] Implement error budget burn rate alerts (1h, 6h, 3d windows)
- [ ] Configure SLO compliance reporting

### Error Budget Management
- [ ] Define error budget policy (freeze deployments at X% consumed)
- [ ] Implement error budget tracking dashboards
- [ ] Configure error budget burn rate alerts
- [ ] Define error budget review cadence
- [ ] Implement error budget-based deployment gates in CI/CD

---

## Azure Monitor Configuration Checklist

### Metrics Collection
- [ ] Enable Azure Monitor for all Azure resources
- [ ] Configure custom metrics for application-specific KPIs
- [ ] Configure Azure Monitor Autoscale with appropriate metrics
- [ ] Set up metric alerts with dynamic thresholds where appropriate
- [ ] Configure metric alert deduplication and suppression
- [ ] Implement alert processing rules for maintenance windows

### Log Analytics
- [ ] Create Log Analytics workspace per environment or region
- [ ] Configure workspace retention (interactive + archive)
- [ ] Enable table-level RBAC for sensitive log data
- [ ] Configure data collection rules (DCR) for all agents
- [ ] Implement workspace transformation rules for data filtering
- [ ] Configure Log Analytics Private Link Scope (AMPLS) for network isolation
- [ ] Set up daily ingestion cap with appropriate threshold
- [ ] Configure commitment tier pricing for cost optimization

### Alerting
- [ ] Define alert severity levels (Sev0-Sev4) and response SLAs
- [ ] Configure action groups for each severity level
- [ ] Implement alert routing to PagerDuty/ServiceNow/Teams
- [ ] Configure alert suppression during maintenance windows
- [ ] Implement alert deduplication to prevent alert storms
- [ ] Define escalation policies for unacknowledged alerts
- [ ] Regularly review and tune alert thresholds
- [ ] Implement alert fatigue monitoring

---

## Grafana Dashboard Checklist

### Dashboard Organization
- [ ] Create folder hierarchy by team/service/environment
- [ ] Implement dashboard naming conventions
- [ ] Create overview dashboards for each service
- [ ] Create drill-down dashboards for detailed analysis
- [ ] Implement dashboard variables for dynamic filtering
- [ ] Create on-call dashboards for incident response
- [ ] Implement executive summary dashboards

### Dashboard Content
- [ ] Include SLO compliance panels on all service dashboards
- [ ] Include error rate, latency, and throughput panels
- [ ] Include infrastructure health panels (CPU, memory, disk, network)
- [ ] Include deployment markers as annotations
- [ ] Include alert status panels
- [ ] Include cost metrics panels
- [ ] Implement time range consistency across panels

### Dashboard Management
- [ ] Implement dashboard-as-code using JSON/Grafonnet
- [ ] Store dashboards in Git repository
- [ ] Implement CI/CD for dashboard deployment
- [ ] Configure dashboard version control
- [ ] Implement dashboard access control using RBAC
- [ ] Regularly review and update dashboards

---

## Prometheus Configuration Checklist

### Scrape Configuration
- [ ] Configure ServiceMonitor for all Kubernetes services
- [ ] Configure PodMonitor for pods without services
- [ ] Configure scrape intervals appropriate for metric volatility
- [ ] Implement metric relabeling to drop unnecessary labels
- [ ] Configure scrape timeouts to prevent slow target issues
- [ ] Implement metric cardinality limits
- [ ] Configure authentication for secure scrape endpoints

### Recording Rules
- [ ] Create recording rules for expensive queries used in dashboards
- [ ] Create recording rules for SLI calculations
- [ ] Create recording rules for error budget calculations
- [ ] Implement recording rule naming conventions
- [ ] Test recording rules before deployment
- [ ] Monitor recording rule evaluation performance

### Alerting Rules
- [ ] Implement multi-window burn rate alerts for SLOs
- [ ] Configure symptom-based alerts (not cause-based)
- [ ] Implement alert inhibition rules to reduce noise
- [ ] Configure alert routing based on labels
- [ ] Test alerting rules using unit tests
- [ ] Implement alert runbook links in annotations

---

## AKS Observability Checklist

### Container Insights
- [ ] Enable Container Insights for all AKS clusters
- [ ] Configure data collection settings (container logs, performance)
- [ ] Enable ContainerLogV2 for improved performance
- [ ] Configure log filtering to reduce noise
- [ ] Set up alerts for pod restart rates
- [ ] Set up alerts for node resource pressure
- [ ] Configure cluster health dashboards

### Kubernetes Metrics
- [ ] Deploy kube-state-metrics
- [ ] Configure node-exporter for node metrics
- [ ] Monitor pod resource requests vs limits
- [ ] Monitor namespace resource quota utilization
- [ ] Monitor PersistentVolume utilization
- [ ] Monitor API server request rates and latency
- [ ] Monitor etcd health metrics
- [ ] Monitor cluster autoscaler activity

### Application Observability
- [ ] Instrument all services with OpenTelemetry
- [ ] Configure trace sampling rates
- [ ] Implement health check endpoints (/health, /ready, /live)
- [ ] Configure liveness and readiness probes
- [ ] Implement structured logging with correlation IDs
- [ ] Configure log level management (dynamic log levels)

---

## Incident Observability Checklist

### During Incident
- [ ] Access primary on-call dashboard
- [ ] Check SLO compliance dashboard for affected services
- [ ] Check error rate and latency dashboards
- [ ] Check infrastructure health dashboards
- [ ] Check recent deployment markers in dashboards
- [ ] Check alert history for related alerts
- [ ] Check Log Analytics for error patterns
- [ ] Check distributed traces for failing requests
- [ ] Check Azure Service Health for platform issues

### Post-Incident
- [ ] Capture timeline of events from monitoring data
- [ ] Identify detection gap (time from incident start to alert)
- [ ] Identify resolution gap (time from alert to resolution)
- [ ] Review alert effectiveness
- [ ] Identify missing monitoring coverage
- [ ] Update runbooks with new diagnostic steps
- [ ] Implement new alerts to detect similar issues earlier

---

## Observability Maturity Model

### Level 1 — Basic
- [ ] Infrastructure metrics collection
- [ ] Basic alerting on resource utilization
- [ ] Centralized log aggregation
- [ ] Basic dashboards

### Level 2 — Intermediate
- [ ] Application performance monitoring
- [ ] Distributed tracing
- [ ] SLO definition and tracking
- [ ] Alert routing and escalation

### Level 3 — Advanced
- [ ] Error budget management
- [ ] Anomaly detection
- [ ] Automated remediation
- [ ] Business KPI monitoring

### Level 4 — Expert
- [ ] Predictive alerting
- [ ] AIOps integration
- [ ] Full observability-driven development
- [ ] Continuous SLO optimization
