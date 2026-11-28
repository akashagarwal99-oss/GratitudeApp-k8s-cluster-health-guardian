# Kubernetes Cluster Health Checker and Auto-Healing

## Problem statement

Managing Kubernetes clusters manually requires continuous monitoring and intervention to maintain availability. For small DevOps teams, recurring troubleshooting and recovery tasks can consume significant time and increase the risk of downtime. An automated health checker can detect common cluster issues, take safe recovery actions, and notify operators when manual intervention is needed.

## Project goals

1. Monitor cluster health, including node conditions, pod status, and resource utilization.
2. Recover from common failures by restarting or rescheduling workloads and, where appropriate, triggering scaling events.
3. Send timely alerts about critical issues and automated recovery actions.
4. Provide a dashboard with current health, historical data, and an auditable record of healing actions.

## Technology choices

- **Languages:** Go for the monitoring and Kubernetes integration components; Python for scripting and initial data processing.
- **Kubernetes API:** Read cluster resources and perform authorized recovery actions.
- **Prometheus:** Collect and expose cluster and application metrics.
- **Grafana:** Visualize health metrics and status.
- **Alertmanager:** Route threshold-based alerts.
- **Slack API or Microsoft Teams:** Notify the DevOps team.
- **Docker:** Package application components for deployment as microservices.

## Sprint plan

Each sprint is planned for 20 hours.

### Sprint 1: Project setup and Kubernetes access

**Tasks**

- Define the project structure and initialize the repository.
- Set up access to a Kubernetes cluster.
- Configure basic API access to nodes, pods, and services.
- Install and configure Prometheus for cluster monitoring.

**Goal:** Establish the project foundation, tooling, and cluster access.

### Sprint 2: Node and pod health monitoring

**Tasks**

- Monitor node and pod health through the Kubernetes API.
- Collect metrics for node and pod status, CPU and memory usage, and pod readiness.
- Begin integrating Prometheus with Grafana.
- Add initial threshold-based alerts for critical health issues.

**Goal:** Provide basic node and pod health checks, metrics, and alerts.

### Sprint 3: Pod recovery

**Tasks**

- Implement pod recovery actions based on health checks, such as restarting or rescheduling workloads.
- Add cleanup for eligible pods in `CrashLoopBackOff` or `Evicted` states.
- Test recovery behavior in a staging environment.
- Log each automated action for audit and reporting.

**Goal:** Automate common pod recovery actions and make them traceable.

### Sprint 4: Scaling and resource balancing

**Tasks**

- Implement node scaling based on resource utilization, subject to cluster-provider support and configured safety limits.
- Configure Horizontal Pod Autoscaling for workloads with high resource demand.
- Evaluate and improve workload distribution across nodes.
- Test scaling and balancing under simulated load.

**Goal:** Improve cluster capacity and workload placement while validating reliability.

### Sprint 5: Alerting and notifications

**Tasks**

- Integrate Slack or Microsoft Teams notifications for critical issues and healing actions.
- Configure Alertmanager rules for different severity levels.
- Test notification delivery and timeliness.
- Document alert configuration and operations.

**Goal:** Keep the DevOps team informed of important issues and automated actions.

### Sprint 6: Dashboard and documentation

**Tasks**

- Develop or configure a dashboard showing health metrics, healing actions, and historical data.
- Integrate Prometheus metrics and alert/action logs into the dashboard.
- Document setup, usage, and troubleshooting.
- Conduct final testing and gather feedback.

**Goal:** Deliver an operational dashboard and deployment-ready documentation.

## Expected deliverables

- Automated Kubernetes cluster health monitoring.
- Pod recovery mechanisms and supported node/workload scaling integrations.
- Real-time alerting and notifications through Slack or Teams.
- A dashboard for current and historical health information.
- Auditable logs of automated healing actions.
- Setup, usage, alerting, and troubleshooting documentation.