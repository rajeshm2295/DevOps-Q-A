DevOps / SRE Interview Preparation – Blobstation + Rheem Production Case Study
Personal interview study notes. Use this as a revision guide, not as a claim that every listed tool was personally configured in production. Distinguish what I operated, what I monitored/coordinated, and what I understand conceptually.
How to use this README
For each technology, prepare four levels:
What it is – simple definition.
How it works – architecture and request/data flow.
How to operate it – commands, configuration and deployment.
How to troubleshoot it – symptoms, checks, mitigation and prevention.
In interviews, be honest about hands-on depth. A strong answer is: “I have worked on monitoring/operations and understand the deployment/configuration flow. I have not independently owned every component end to end, but this is how I would approach it.”

PART A – My introduction and experience
1. Tell me about yourself
“Hello, my name is Rajesh Munshi.
I completed my Diploma from Government Polytechnic, Rajkot, in 2016. I have around 9 years of IT experience. Initially, I worked as a System Administrator, and for the past several years I have been working in SRE and DevOps-related roles.
Currently, I am working as an SRE/DevOps Engineer at ACL Digital.
My primary responsibility is to maintain the stability, availability, and performance of infrastructure and applications. I work with AWS, Docker, Kubernetes, Jenkins, Datadog, Prometheus, Grafana, Loki, and MongoDB.
Apart from my technical responsibilities, I also handle Shift Lead activities. During P1 incidents, I initiate and manage War Rooms, coordinate with cross-functional teams, drive troubleshooting activities, and prepare RCA documents.
I also create and maintain SOPs, runbooks, and knowledge base articles to improve operational efficiency. Additionally, I conduct daily internal and client meetings and coordinate operational activities with my team.
My main focus is on production reliability, proactive monitoring, incident management, and continuous operational improvement. Thank you.”

Important CV consistency check: the CV version supplied lists ACL Digital from February 2024 onward and earlier roles from January 2015. It also says “5+ years AWS Cloud, Microsoft Azure Cloud and DevOps.” Make sure the years you quote in the interview match the final resume and your actual responsibilities. Do not give different experience numbers in different rounds.

3. My responsibilities – short answer
Monitor production infrastructure, applications, APIs, and user experience.
Validate alerts using dashboards, metrics, logs, and synthetic checks.
Perform initial troubleshooting and coordinate with Application, DevOps, Database, Cloud, and Infrastructure teams.
Initiate and manage P1/P2 incident War Rooms.
Track incident timeline, stakeholder communication, mitigation, recovery, and RCA.
Create and maintain SOPs, runbooks, RCA documents, and knowledge-base articles.
Improve monitoring quality, reduce false positives, and automate operational workflows.
Support shift handovers and guide L1 engineers.

4. How I describe my hands-on depth
Use clear distinctions:
Hands-on / owned: tasks I personally configured, executed, tested, or maintained.
Operations / monitoring: systems I monitored and troubleshot, while another engineering team owned code or platform changes.
Working knowledge: technologies I understand and can explain, but have not independently operated end to end.
Do not claim database replication, Terraform module ownership, Helm chart authoring, or application deployments unless you can explain a real change you personally performed.

PART B – RheemConnect production architecture
4. What the supplied architecture documents show
The uploaded RheemConnect architecture documents show a hybrid/multi-cloud application ecosystem using both AWS and Google Cloud Platform (GCP). They show ClearBlade platform components, MongoDB and PostgreSQL dependencies, multiple application adapters and portals, and external platform integrations.
The 2025 system component list includes:
RC Core System and RC Application – GCP, ClearBlade, JavaScript/ES6; MongoDB is listed for the core/application components, and PostgreSQL is listed for RC Application.
RheemPartner Core System and RheemPartner Application – GCP/ClearBlade.
RC IA Data Processing Service – GCP/ClearBlade.
TVE & TVM Application – GCP/ClearBlade.
RC Datalake Solution – AWS, Python/Pandas and AWS data services/Athena.
RC ES Solution – AWS; Elasticsearch, Route 53, ALB, Kinesis, Firehose, Lambda, S3, EKS, EC2/EBS, Logstash, Kubernetes, EFS, CloudWatch, Terraform and Helm charts are listed.
RC EcoNet API – AWS API Gateway, Route 53, EKS, ElastiCache/Redis and Grafana; NestJS/Jenkins are listed.
Other AWS components include WiFi adapter, Sidewalk adapter, Alexa skills, Samsung SmartThings connector/callback Lambdas, OAuth webapp, Ops Portal, DR Admin/Partner portals, DR APIs, VEN service, RES Portal and RMP Portal.
GCP also hosts Google Home Skills using Google Functions/Smart Home Skills.
The 2026 architecture sheet shows a revised component inventory. It lists Firebase for in-app push notifications/app analytics, Twilio for SMS to contractors/homeowners, xWeather/Aeris for thermostat weather, DigiCert for public TLS certificates, Mapbox for TVM map locations, and myRheem for warranty/contractor integration.
Do not assume every component in the 2025 and 2026 diagrams is deployed in exactly the same way today. They are architecture snapshots with different dates and component inventories. Confirm the current production design with the platform/application team.
5. Architecture component inventory – interview view
Layer / component
What it does
What to monitor / troubleshoot
End-user device / thermostat / mobile app
Produces user actions and device telemetry
Device connectivity, request success, latency, event/message flow
ClearBlade platform
IoT/application platform shown for core RheemConnect components
Platform health, service/container health, queues, message rates, latency
AWS services
Hosts several APIs, portals, adapters, data and integration services
EC2/EKS/Lambda/API Gateway/ALB/S3/CloudWatch health, quotas, network
GCP services
Hosts ClearBlade-related components and Google integrations
Service health, workloads, connectivity, platform-specific monitoring
MongoDB
Document database dependency shown for several components
Connections, CPU, memory, read/write latency, replication/cluster health
PostgreSQL
Relational database dependency shown for selected components
Connections, locks, query latency, CPU/storage, replication if configured
Redis / ElastiCache
Cache dependency listed for EcoNet API
Memory, evictions, connections, hit ratio, latency
Elasticsearch / Logstash / Kinesis / Firehose
Search, log and streaming/data flow components listed for RC ES
Ingestion lag, indexing errors, queue/back-pressure, storage, cluster health
Portals / React SPA
User-facing web interfaces
Availability, HTTP status, browser errors, API calls, synthetic checks
External services
Firebase, Twilio, xWeather, DigiCert, Mapbox, myRheem
API availability, auth/cert expiry, rate limits, latency, vendor incidents

6. How to explain the high-level request flow
Use this as a logical explanation, not as a claim that every request follows one identical route:
A homeowner, contractor, thermostat, or connected device initiates an action.
The request/event reaches the relevant application, portal, adapter, or IoT platform component.
Depending on the component, processing occurs on GCP/ClearBlade or AWS-hosted services.
Application services communicate with required data stores such as MongoDB, PostgreSQL, Redis, or data/search services.
Integrations may call external providers such as Twilio, Firebase, weather, certificate, mapping, or warranty services.
Monitoring/logging systems provide operational visibility.
If a failure or performance degradation occurs, NOC validates the alert, assesses impact, opens/coordinates an incident, and engages the owning engineering team.
7. Architecture interview questions
Q1. Is RheemConnect single-cloud or multi-cloud?
Answer: The architecture documents show components across AWS and GCP. Some ClearBlade-based core components are listed on GCP, while multiple portals, APIs, adapters, data and integration components are listed on AWS. So I describe it as a hybrid/multi-cloud application ecosystem.
Q2. Why might an application use both AWS and GCP?
Answer: Different platforms or services may have been selected for specific application requirements, existing integrations, managed capabilities, or business decisions. Multi-cloud can provide flexibility, but it also increases operational complexity around identity, networking, monitoring, cost, and incident ownership.
Q3. What is ClearBlade in this architecture?
Answer: The architecture identifies ClearBlade as the platform for several RheemConnect core and application components. Operationally, I would monitor the health of its services/containers, message flow, queues, latency, and connectivity to dependent databases and integrations. The exact internal ClearBlade topology should be confirmed with its platform owner.
Q4. What would you check if the portal is unavailable?
Answer: I would first verify the user impact and HTTP response. Then check DNS, CDN/CloudFront if applicable, load balancer/API availability, application health, recent deployments, logs, and dependencies such as database or external APIs. I would compare synthetic checks with real-user monitoring and escalate to the owning team with evidence.
Q5. What if the application is healthy but users cannot log in?
Answer: Check DNS/TLS, authentication endpoint, OAuth configuration, token expiry, identity provider availability, API response, browser console/network errors, and recent secret/certificate/config changes. Confirm whether the issue affects all users or a specific user group/region.
Q6. How would you troubleshoot an API returning 5xx?
Answer: Identify the endpoint, time window, error rate, and affected environment. Check API Gateway/load balancer metrics, upstream target health, application logs, pod/instance health, dependency latency, database connection pool, and recent changes. Correlate traces/logs/metrics and involve the application owner. Mitigate through rollback, scaling, or dependency recovery only after identifying a safe action.

PART C – Rheem NOC monitoring and incident operations
8. Monitoring approach
A useful production monitoring model has four signals:
Metrics: numeric time-series data such as CPU, memory, disk, request rate, error rate, latency, queue depth, container restarts.
Logs: timestamped event records, errors, warnings, stack traces, authentication failures, application messages.
Traces: request journey across services, showing where latency or failure occurs.
Synthetic monitoring: scheduled tests that simulate a user journey or API request to validate availability from a defined location/environment.
What I monitor
Area
Example checks
Infrastructure
CPU, memory, disk, network, load, instance status
Kubernetes
Node readiness, pod restarts, Pending/Evicted pods, CPU/memory requests and limits
Application/API
Availability, latency, 4xx/5xx rate, throughput, health endpoints
Database
Connection count, CPU, memory, read/write latency, storage, replication health where applicable
IoT/message flow
MQTT message rate, dropped messages, shared topic queue depth, processing lag
User experience
Synthetic login/API checks, RUM/browser errors, page load time
Cost
AWS/GCP spend trends, idle resources, unnecessary environments, data transfer

Metrics vs logs vs traces
Interview answer: “Metrics tell me what is happening and how much; logs help me understand the event details; traces show the end-to-end request path and where time is spent. I correlate all three during troubleshooting.”
Prometheus and Grafana
Prometheus scrapes metrics from configured targets/exporters and stores time-series data.
Exporters expose metrics, for example Node Exporter for Linux host metrics.
PromQL is used to query metrics.
Alertmanager handles alert grouping, routing, and notifications.
Grafana visualizes metrics from Prometheus and other data sources.
Example commands:
systemctl status prometheus
systemctl status node_exporter
curl http://localhost:9100/metrics
Example PromQL:
```promql
up
rate(node_cpu_seconds_total[5m])
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
node_memory_MemAvailable_bytes
```

Datadog
Agent collects host/integration metrics and logs where configured.
Monitors evaluate conditions and trigger alerts.
Dashboards visualize metrics.
Synthetic tests periodically validate URLs, APIs, or browser journeys.
RUM captures real-user browser/application experience.
Integrations connect cloud services and other platforms.
Troubleshooting an alert:
Check monitor name, scope, tags, threshold, duration and evaluation window.
Verify whether the signal is still active.
Compare with related metrics/logs and recent changes.
Check whether it is a real incident, expected maintenance, or false positive.
Communicate impact and assign ownership.
Tune the monitor only after understanding the cause.
Loki and Promtail
Promtail collects and forwards logs to Loki (in setups using Promtail).
Loki stores/indexes log labels and supports LogQL queries.
Grafana is commonly used to search and visualize Loki logs.
Example LogQL:
```logql
{app="my-service"} |= "error"
{namespace="production"} |~ "(?i)timeout|exception|failed"
```

CloudWatch
CloudWatch provides AWS metrics, logs, alarms, dashboards, and event-based monitoring. Check EC2, EKS, Lambda, API Gateway, ALB and application log groups as relevant.

9. Actual Rheem NOC major-incident / War Room SOP
The supplied SOP authored by Rajesh describes the following sequence for a ClearBlade RC production dashboard spike.
Phase 1 – Identification and escalation
Detect a spike on the ClearBlade RC Production Dashboard.
Notify the Rheem-NOC-Offshore Google Chat group, including internal NOC, L2, L3 and manager.
Post spike details in the RC Prod - DataDog Alerts Microsoft Teams channel.
Observe metrics for five minutes. If the state remains critical and does not return to normal, initiate the War Room protocol.
Phase 2 – War Room activation
Create a dedicated Microsoft Teams channel under Rheem NOC Alert.
Use a meaningful channel name, for example: WAR Room - RC MQTT Spikes and Dropped messages [Current Date].
Add the NOC team and relevant L2/L3 engineers.
Create an incident entry on the Status.io Incident Page to notify downstream business owners.
Phase 3 – Live incident management
Start a live bridge/call in the War Room channel. The NOC Commander hosts and drives communication.
Gather initial data points from the L2 Monitoring Engineer; obtain deeper system insights and logs from L3.
Create a draft RCA page during the call and record timeline events and technical details in real time.
Phase 4 – Updates and mitigation
Post regular progress updates in Teams and Status.io.
Identify the team working on the issue and communicate the current action, e.g. development team investigating database latency.
When temporary mitigation or resolution is applied, broadcast it in Teams and update Status.io.
Phase 5 – Stability and closure
If a 24-hour stability check is required, hand over incident context, metrics and pending actions to the next shift.
After 24 hours of sustained stability is verified, update Status.io to Operational/Resolved, post the final update, and complete the RCA.
Special warning from the SOP – maintenance and container restarts
During a production incident, check whether the ClearBlade team is performing platform upgrades or maintenance. Concurrent upgrade activity can cause coordinated container restarts (the SOP gives container-3 as an example), potentially worsening memory pressure and creating post-restart queue plateaus. The NOC Commander should record these platform events in the incident timeline.
P1 incident interview answer
“When I detect a critical production alert, my first priority is to validate the impact and coordinate service restoration. In the Rheem process, I check the ClearBlade production dashboard and Datadog alert, notify the NOC/L2/L3 stakeholders, and observe the metrics for the defined validation period. If the issue remains critical, I create the dedicated Teams War Room, add the required engineers, and publish the incident on Status.io.
As NOC Commander, I host the bridge, collect initial findings from L2 and deeper technical findings from L3, maintain the incident timeline, and coordinate the application, platform, database, and infrastructure teams. I provide regular stakeholder updates. Once mitigation is applied, I monitor stability, complete the handover if required, and prepare the RCA with impact, timeline, root cause, resolution, and preventive actions.”
RCA structure
Incident title:
Incident ID:
Environment:
Start time:
Detection time:
Mitigation time:
Resolution time:
Business/customer impact:
Affected services/components:
Symptoms and alerts:
Incident timeline:
Technical investigation:
Root cause:
Contributing factors:
Mitigation/workaround:
Permanent fix:
Validation performed:
Preventive actions:
Action owner and due date:
Post-incident monitoring:
Example incident: MQTT spikes / dropped messages
The SOP's example describes continuous spikes in MQTT Shared Topic Dropped Messages Per Second and MQTT Shared Topic Queues in the rheemprod environment. The incident update history also mentions a surge in partnerData/equipmentData webhook traffic. Do not assume that this traffic surge was the final root cause unless the final RCA confirms it.
A sensible investigation checklist:
Confirm which shared topic, nodes, containers and time window are affected.
Compare incoming message rate, dropped messages/sec, queue depth and processing rate.
Check consumer/worker health, restarts, memory pressure and CPU.
Check database latency/connections and downstream dependency health.
Check platform maintenance/upgrade and container restart timeline.
Correlate webhook/request traffic with queue growth.
Ask L3/platform team for detailed platform logs and traces.
Record every mitigation and its impact in the timeline.

10. Rheem Jira automation examples from supplied documents
A. Shift-wise ticket assignment – round robin
Purpose: automatically assign new NOC Jira tickets to team members according to shift time, using round-robin distribution to balance workload.
The supplied document lists these shift windows:
12:00 AM–10:00 AM: morning-shift members (alternative assignment if required).
10:00 AM–3:00 PM: morning-shift members.
3:00 PM–7:00 PM: alternate morning and afternoon shift members.
7:00 PM–12:00 AM: afternoon-shift members.
The Jira Automation rule uses:
Trigger: work item created.
Condition: status is To Do.
Time-based smart values converted to Asia/Kolkata.
Round-robin assignment to a user list.
Transition to In Progress (one branch includes a short delay and then transition to Pending).
Example smart value:
{{now.convertToTimeZone("Asia/Kolkata").format("H")}}
Important review point: the document's explanatory text and visible rule screenshots contain slightly different hour comparisons/branch thresholds. Do not quote an exact boundary expression from memory. Explain the business logic and verify the live Jira rule before changing it.
Interview answer: “I configured a Jira automation workflow to distribute incoming NOC tickets based on IST shift windows. The rule checks the issue creation event and status, evaluates the current IST hour, then assigns the issue using round-robin logic to the relevant shift member list. This helps balance ticket ownership and reduce manual assignment.”
B. Link similar tickets to a parent and auto-close duplicates
Purpose: when tickets with the same summary are created in the NOCOPS project on the same day, keep the earliest ticket as the parent, link subsequent matching tickets to it, and transition the matching tickets through the documented workflow to Done.
JQL shown in the document:
```jql
project = NOCOPS
AND summary ~ "\"{{issue.summary}}\""
AND created >= startOfDay()
AND created <= endOfDay()
AND key != {{issue.key}}
ORDER BY created ASC
```

Logic:
Trigger when a work item is created.
Look up same-summary tickets in NOCOPS created on the same day.
Exclude the current issue.
Sort oldest first.
If {{lookupIssues.size}} is greater than 0, link the new ticket to the existing matching issue.
The documented automation uses short delays and transitions the matched ticket through Pending to Done.
The test evidence includes NOCOPS-1520 linked with NOCOPS-1505, and a separate parent NOCOPS-1512 with child tickets NOCOPS-1513, 1514, 1516, 1517, 1518 and 1519.
Operational caution: auto-closing should only be used where the alert/ticket grouping criteria are safe. Similar summaries do not always guarantee the same root cause. Validate alert identity, environment, time window and ownership to avoid closing a distinct incident incorrectly.
C. Synthetic monitor for MyRheem
The supplied ticket is titled Create Synthetic Monitor for MyRheem. Its PDF is a screenshot-based ticket and the text is not reliably extractable. Do not invent its exact URL, test steps, assertion, interval, or credentials from the title alone.
Interview explanation – general synthetic monitoring concept: “A synthetic monitor periodically simulates a user journey or API request. For a MyRheem check, I would validate the approved login or critical user journey/API, response status, expected page or response content, latency, and alert routing. Credentials should be stored securely, not hard-coded. The exact steps and assertions must match the actual Jira ticket and configured monitor.”

PART D – Linux and networking interview Q&A
11. Linux basics
Q1. What is Linux?
Linux is an open-source operating system widely used for servers, cloud infrastructure, containers, and automation. DevOps engineers use it to host applications, run services, execute scripts, and troubleshoot production systems.
Q2. How do you check CPU, memory and disk?
top
htop
uptime
free -h
df -h
du -sh /var/log/*
ps aux --sort=-%cpu | head
top shows process/resource usage, free -h shows memory, df -h shows filesystem usage, and du helps locate large directories.
Q3. Process vs service?
A process is a running program instance. A service is a background system component managed by a service manager such as systemd.
ps aux | grep nginx
systemctl status nginx
systemctl restart nginx
Q4. Disk is 100% full. What do you do?
df -h
df -i
du -xhd1 /var 2>/dev/null | sort -h
find /var/log -type f -size +500M -ls
Identify the filesystem and large files/directories, check inode usage, logs, temp files, backups and container logs. Do not delete files blindly. Rotate/compress logs or expand storage through the approved process.
Q5. How do you check listening ports?
ss -tulpn
sudo lsof -i :80
sudo firewall-cmd --list-all
Q6. How do you check service logs?
journalctl -u nginx --since "30 minutes ago"
journalctl -u nginx -f
tail -f /var/log/nginx/error.log
Q7. What is DNS?
DNS resolves a domain name to an IP address.
dig example.com
nslookup example.com
If IP access works but domain access fails, check DNS resolution, record values, resolver, TTL and network path.
Q8. TCP vs UDP?
TCP is connection-oriented and provides ordered, reliable delivery. UDP is connectionless and has lower overhead but does not guarantee delivery or ordering. Use cases depend on the protocol and application.
Q9. 502 vs 503 vs 504?
502 Bad Gateway: proxy/gateway received an invalid response from upstream or could not communicate correctly.
503 Service Unavailable: service is unavailable or has no healthy capacity.
504 Gateway Timeout: upstream did not respond within the gateway timeout.
Q10. Ping works but application is unavailable. Why?
Ping only checks ICMP reachability; it does not prove that the application port is open or the service is healthy.
nc -zv host 443
curl -vk https://host/
ss -tulpn
Check service status, port, firewall/security group, NACL, load balancer health, TLS and application logs.

PART E – Docker Q&A and production operations
12. Docker fundamentals
Q1. What is Docker?
Docker is a containerization platform used to package an application and its dependencies into an image so it can run consistently across environments.
Q2. Image vs container?
An image is the packaged template; a container is a running or stopped instance created from that image.
docker images
docker ps -a
docker run -d --name web -p 8080:80 nginx
Q3. What is a Dockerfile?
A text file containing instructions to build an image.
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Q4. RUN vs CMD vs ENTRYPOINT?
RUN: executes while building the image.
CMD: default command/arguments when starting the container; can be overridden.
ENTRYPOINT: defines the main executable; runtime arguments are commonly passed to it.
Q5. What is a Docker volume?
A persistent storage mechanism independent of a container's writable layer.
docker volume create appdata
docker run -d --name db -v appdata:/var/lib/postgresql/data postgres
Use the correct database path, backup strategy and permissions. A volume alone is not a backup.
Q6. COPY vs ADD?
COPY copies files/directories. ADD also supports local tar extraction and remote URL sources. Prefer COPY for ordinary file copying.
Q7. Docker network types?
Bridge, host, none and overlay are common network drivers. Containers on a user-defined bridge network can communicate by container name.
docker network create app-net
docker network ls
docker network inspect app-net
Q8. How do you troubleshoot a restarting container?
docker ps -a
docker logs --tail 200 <container>
docker inspect <container>
docker stats
docker events
Check exit code, logs, OOMKilled, health check, entrypoint, environment variables, mounted files, permissions, port conflicts and dependency availability. Do not blindly restart repeatedly.
Q9. Docker Compose vs Kubernetes?
Compose defines and runs multi-container applications, commonly for local development or simpler environments. Kubernetes orchestrates containers across a cluster and provides scheduling, self-healing, service discovery, scaling and rollout controls.
Q10. What is a multi-stage build?
It uses multiple build stages so build tools/dependencies are not copied into the final runtime image, reducing image size and attack surface.
```dockerfile
FROM node:22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build


FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

Q11. How do you reduce Docker image size and improve security?
Use a small trusted base image, multi-stage builds, .dockerignore, pinned versions/digests, non-root user, minimal packages, vulnerability scanning, and no secrets in image layers.
Q12. How do you publish an image to Amazon ECR?
Typical flow: authenticate Docker to ECR, build, tag, push, then update the deployment to use the new immutable tag.
aws ecr get-login-password --region <region> \
 | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com

docker build -t my-service:1.0.0 .
docker tag my-service:1.0.0 <account>.dkr.ecr.<region>.amazonaws.com/my-service:1.0.0
docker push <account>.dkr.ecr.<region>.amazonaws.com/my-service:1.0.0

PART F – Kubernetes, EKS and Helm
13. Kubernetes fundamentals
Q1. What is Kubernetes?
Kubernetes is a container orchestration platform. It automates deployment, scheduling, scaling, service discovery and recovery of containerized applications.
Q2. What are control plane and worker nodes?
The control plane manages cluster state and scheduling. Worker nodes run application workloads in Pods. In EKS, AWS manages the Kubernetes control plane; customer-managed or managed node groups provide worker capacity.
Q3. What is a Pod?
The smallest deployable Kubernetes unit. A Pod can contain one or more closely related containers sharing network identity and optionally storage.
Q4. Deployment vs StatefulSet vs DaemonSet?
Deployment: stateless/reproducible workloads with rolling updates.
StatefulSet: workloads needing stable identity and/or persistent storage.
DaemonSet: runs a Pod on each selected node, commonly agents/log collectors.
Q5. What is a Service?
A stable network endpoint for a group of Pods. Common types: ClusterIP, NodePort and LoadBalancer.
Q6. What is Ingress?
An API object that defines HTTP/HTTPS routing from outside the cluster to Services. It needs an Ingress Controller to implement the routing.
Q7. Requests vs limits?
Requests are used by the scheduler to place Pods and represent expected resource reservation. Limits cap resource usage. CPU limits can throttle; memory-limit breaches can cause OOMKilled.
Q8. Pod is Pending. What do you check?
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl describe nodes
Check insufficient CPU/memory, taints/tolerations, node selectors/affinity, PVC binding, image pull issues, quotas and scheduling events.
Q9. Pod is CrashLoopBackOff. What do you check?
kubectl logs <pod> -n <namespace> --previous
kubectl describe pod <pod> -n <namespace>
kubectl get pod <pod> -n <namespace> -o yaml
Check application logs, exit code, startup command, config/secrets, probes, dependency access, permissions and OOMKilled.
Q10. How do you perform a rolling restart and rollback?
kubectl rollout status deployment/<name> -n <namespace>
kubectl rollout history deployment/<name> -n <namespace>
kubectl rollout restart deployment/<name> -n <namespace>
kubectl rollout undo deployment/<name> -n <namespace>
Verify readiness, error rate and application health after rollout.
14. Helm – CV technology
What is Helm?
Helm is a package manager for Kubernetes. It packages Kubernetes manifests into reusable Charts and manages application installations as Releases.
Main Helm chart structure
myapp/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml
    service.yaml
    ingress.yaml
  charts/
Chart.yaml: chart name, version, app version and metadata.
values.yaml: default configurable values.
templates/: Kubernetes YAML templates with Helm templating.
charts/: chart dependencies.
Common commands
helm version
helm repo add <repo-name> <repo-url>
helm repo update
helm search repo <chart>
helm show values <repo>/<chart>
helm create myapp
helm lint ./myapp
helm template myapp ./myapp
helm install myapp ./myapp -n production --create-namespace
helm list -n production
helm upgrade myapp ./myapp -n production -f values-prod.yaml
helm history myapp -n production
helm rollback myapp 1 -n production
helm uninstall myapp -n production
Helm interview questions
Q1. Chart vs Release? A Chart is the package/template. A Release is an installed instance of that chart in a Kubernetes cluster.
Q2. Why use values.yaml? It separates environment-specific configuration from templates. The same chart can be deployed to dev, staging and production with different values files.
Q3. How do you troubleshoot a failed Helm upgrade?
helm status <release> -n <namespace>
helm history <release> -n <namespace>
helm get values <release> -n <namespace>
helm get manifest <release> -n <namespace>
kubectl get pods -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
Review Helm history, rendered manifest, values, Kubernetes events, image tag, probes, secrets/config, PVCs and resource limits. Roll back only after checking impact and change history.
Q4. How do you validate a chart before production? helm lint, helm template, schema/value review, security scan, test in non-production, validate resources/probes/configuration and use an approved rollout strategy.
CV honesty note: Your CV says you develop/maintain Helm charts and perform Helm-based EKS deployments. Be prepared to explain a real chart you changed: values, templates, deployment/service, environment overrides, release upgrade and rollback. If you only supported or observed a chart deployment, describe that accurately.

PART G – AWS interview Q&A
15. AWS core services
Q1. What is EC2?
Elastic Compute Cloud provides virtual machines. Important operational areas include instance type, AMI, key pair, EBS, security groups, IAM role, user data, monitoring and backup.
Q2. What is an AMI?
An Amazon Machine Image is a template used to launch EC2 instances, containing an OS and optionally preinstalled software/configuration.
Q3. Security Group vs NACL?
Security Groups are stateful and attached to network interfaces/resources. NACLs are stateless subnet-level filters with inbound and outbound rules.
Q4. What is a VPC?
A logically isolated virtual network in AWS. It contains subnets, route tables, gateways, security controls and network interfaces.
Q5. Public vs private subnet?
A public subnet has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway; outbound internet access may use NAT. Public IP alone does not make a resource safely reachable.
Q6. ALB vs NLB?
ALB operates at Layer 7 and supports HTTP/HTTPS routing by host/path and other application features. NLB operates at Layer 4 and handles TCP/UDP/TLS traffic with high performance and static IP options.
Q7. What is Auto Scaling?
It adjusts EC2 capacity based on policies/schedules/health. It helps match capacity to demand and replace unhealthy instances. Scaling policy, health checks, cooldown/warm-up and desired/min/max capacity matter.
Q8. What is S3 versioning?
It preserves multiple versions of an object. It helps recover from accidental overwrite/deletion, but lifecycle policies and cost must be managed. Versioning is not a substitute for a complete backup/DR strategy.
Q9. What is IAM Role?
An IAM role provides temporary credentials to trusted principals/services. Use least privilege, avoid hard-coded access keys, and prefer roles for EC2, Lambda and workloads where supported.
Q10. What is CloudFront?
A content delivery network that caches content at edge locations. Common origin patterns include S3 and application load balancers. Troubleshoot cache behavior, origin health, TLS, DNS and invalidation.
Q11. What is Lambda?
A serverless compute service that runs code in response to events. Check trigger configuration, execution role, timeout, memory, concurrency, retries, DLQ/destinations and CloudWatch logs.
Q12. What is API Gateway?
A managed API front door for HTTP/REST/WebSocket APIs. It can integrate with Lambda and other backends. Monitor 4xx/5xx, latency, throttling, auth, integration timeout and backend health.
Q13. What is EKS?
Amazon Elastic Kubernetes Service is AWS's managed Kubernetes service. AWS manages the Kubernetes control plane; workloads run on worker nodes such as EC2 managed node groups or supported compute options.
Q14. How do you troubleshoot high CPU on EC2?
Validate the alert, check CPU/memory/disk I/O/network, identify top processes, correlate application logs and recent deployments, check traffic and dependencies, and coordinate a safe mitigation. Never kill a process solely because it uses high CPU.
top
ps aux --sort=-%cpu | head
free -h
iostat -xz 1
uptime
journalctl --since "30 minutes ago"
Q15. How do you optimize AWS cost?
Right-size resources using utilization history, stop unused non-production resources, review unattached EBS/idle load balancers/old snapshots, apply S3 lifecycle policies, use Savings Plans/Reserved Instances where usage is predictable, review data transfer and use Cost Explorer/Budgets. Do not reduce production capacity without availability/performance analysis.

PART H – Terraform and IaC
16. What is Infrastructure as Code?
IaC defines infrastructure in version-controlled configuration files so environments can be provisioned consistently, reviewed, repeated and audited.
Terraform basic workflow
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform output
terraform destroy
Terraform concepts
Provider: plugin to interact with AWS/Azure/GCP, etc.
Resource: infrastructure object to create/manage.
Data source: reads existing information.
Variable: input parameter.
Output: exposes useful result.
Module: reusable group of Terraform configuration.
State: maps Terraform configuration to real infrastructure objects.
Backend: stores state, often remotely with locking.
Terraform interview questions
Q1. What is terraform plan? It previews the proposed changes before apply.
Q2. Why is state important? It tracks the relationship between Terraform configuration and real resources. Protect it, restrict access, enable locking/versioning where supported, and never edit it casually.
Q3. What if state is lost? Stop further applies, recover from a protected backend version/backup if available, inspect real infrastructure, and carefully reconcile/import resources. Do not create duplicate infrastructure blindly.
Q4. What is a module? A reusable package of Terraform resources and variables/outputs, used to standardize infrastructure patterns.
Q5. How do you protect secrets? Avoid hard-coding; use secret managers, sensitive variables, encrypted remote state, restricted IAM access, and avoid exposing secrets in logs/plans.
Q6. Terraform vs CloudFormation? Terraform is a multi-cloud IaC tool using providers. CloudFormation is AWS-native infrastructure provisioning using templates.
CV honesty note: Your CV states modular Terraform IaC. Be ready to discuss a real module structure, input variables, outputs, remote state and review process. Do not invent a module you have not built.

PART I – CI/CD and deployment
17. CI/CD concepts
Continuous Integration: frequently merge code and automatically build/test it.
Continuous Delivery: keep changes deployable, with production release often requiring approval.
Continuous Deployment: qualifying changes are automatically deployed to production.
Typical pipeline
Developer pushes code to Git.
CI system checks out code.
Build and unit tests run.
Static analysis/security checks run (e.g. SonarQube).
Docker image is built and tagged.
Image is scanned and pushed to registry such as ECR.
Deployment updates Kubernetes/EC2/application platform.
Smoke tests and health checks run.
Monitoring validates stability; rollback is available.
Jenkins interview questions
Q1. What is Jenkins? An automation server used to build CI/CD pipelines through jobs or Pipeline-as-Code (Jenkinsfile).
Q2. What is a Jenkinsfile? A text file defining pipeline stages, agents, environment, steps, conditions and post actions.
Q3. What is a Jenkins agent? A worker that executes pipeline steps. The controller schedules and manages jobs.
Q4. How do you secure Jenkins? RBAC, least privilege, credentials store, secret masking, agent isolation, plugin updates, network restrictions and audit logs.
Q5. Pipeline failed. What do you check? Identify failed stage, console log, agent availability, credentials, dependency access, build/test output, registry, artifact and deployment permissions.
Azure DevOps / GitLab CI / GitHub Actions / CircleCI
All can automate build, test, scan, package and deploy stages. Their syntax and runner/agent model differ, but the pipeline principles are similar.
SonarQube
Static code analysis platform that reports bugs, vulnerabilities, code smells and coverage/quality metrics. A Quality Gate can fail a pipeline when defined thresholds are not met. It does not replace runtime security testing.
Deployment interview answer
“I follow a controlled deployment process. First, I review the approved change, release notes, artifact/image tag, dependencies, backup and rollback plan. I validate the target environment and configuration, deploy through the approved pipeline, monitor rollout and health checks, and run smoke tests. I then check application logs, metrics, API response and user experience. If the release causes critical issues, I follow the rollback procedure and communicate status to stakeholders.”

PART J – IIS, Apache and Nginx installation/configuration
18. IIS – Internet Information Services (Windows)
IIS is Microsoft's web server for hosting websites and web applications on Windows Server.
Basic installation using PowerShell (Windows Server)
```powershell
Install-WindowsFeature -Name Web-Server -IncludeManagementTools
Get-Service W3SVC
Start-Service W3SVC
```

Key IIS concepts
Website: hosted site definition.
Application Pool: worker-process isolation and runtime identity.
Binding: IP, port and hostname mapping.
Physical path: directory containing application files.
w3wp.exe: IIS worker process.
web.config: application/server configuration.
IIS logs: commonly under C:\inetpub\logs\LogFiles.
IIS troubleshooting
Check site and application pool state.
Check binding/hostname/port and DNS.
Check Windows Firewall and load balancer.
Check application pool identity and folder permissions.
Check Event Viewer and IIS logs.
Check .NET/runtime/module compatibility.
Validate backend/database/API dependencies.
Useful PowerShell:
```powershell
Get-Website
Get-WebAppPoolState -Name "DefaultAppPool"
Get-Service W3SVC
```

19. Apache HTTP Server
Apache is a widely used web server. On Ubuntu/Debian:
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable --now apache2
sudo systemctl status apache2
sudo apachectl configtest
Common paths:
Main config: /etc/apache2/apache2.conf
Virtual hosts: /etc/apache2/sites-available/
Enabled sites: /etc/apache2/sites-enabled/
Logs: /var/log/apache2/access.log, /var/log/apache2/error.log
Enable site/modules:
sudo a2ensite example.conf
sudo a2enmod rewrite
sudo apachectl configtest
sudo systemctl reload apache2
Troubleshoot:
sudo ss -tulpn
sudo journalctl -u apache2 -n 100
sudo tail -f /var/log/apache2/error.log
curl -I http://localhost
20. Nginx
Nginx is a web server, reverse proxy, load balancer and static-content server.
Ubuntu installation:
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo nginx -t
sudo systemctl reload nginx
Example reverse proxy:
```nginx
server {
    listen 80;
    server_name app.example.com;


    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Important commands:
sudo nginx -t
sudo systemctl status nginx
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
curl -v http://127.0.0.1:3000
ss -tulpn
Nginx interview scenarios
502 Bad Gateway: check whether upstream app is running, correct upstream host/port, socket permissions, network connectivity, app logs and Nginx error log.
503 Service Unavailable: check whether healthy upstream targets exist, app capacity, maintenance mode, load balancer health and resource exhaustion.
504 Gateway Timeout: check upstream response time, DB/API latency, network path, application thread/connection pools and timeout settings. Increasing timeout without finding the cause may hide the issue.
Reverse proxy vs load balancer: reverse proxy receives client requests and forwards them to backend servers. A load balancer distributes requests across multiple backends. Nginx can perform both roles.

PART K – Databases and replication
21. MongoDB basics
MongoDB is a document-oriented NoSQL database. It stores data in BSON documents grouped into collections.
Important operational checks:
Connection count and connection failures.
CPU, memory, disk and storage.
Read/write latency and slow queries.
Index usage and collection growth.
Replica set health and replication lag (if using a replica set).
Authentication, network access and TLS.
Useful shell commands (with authorized access):
db.adminCommand({ ping: 1 })
db.serverStatus()
rs.status()
rs.printReplicationInfo()
22. PostgreSQL basics
PostgreSQL is an open-source relational database using SQL.
Operational checks:
Connection count and pool saturation.
CPU, memory, disk space and IOPS.
Slow queries, locks and deadlocks.
WAL generation and disk usage.
Backup status and restore testing.
Replication lag and standby status where configured.
Example SQL:
SELECT now();
SELECT count(*) FROM pg_stat_activity;
SELECT * FROM pg_stat_replication;
23. What is database replication?
Replication maintains copies of data on one or more additional database nodes. It supports availability, read scaling in some architectures, and disaster recovery depending on design.
MongoDB replica set
Common members include primary and secondary nodes. The primary accepts writes; secondaries replicate the oplog. Elections can select a new primary if the current primary becomes unavailable, subject to replica-set configuration and quorum.
PostgreSQL replication
Streaming replication commonly sends WAL records from primary to standby. It can be synchronous or asynchronous. Failover requires a controlled process or a configured HA manager/service.
Replication interview questions
Q1. Replication vs backup? Replication copies changes to another node; accidental deletes/corruption can replicate too. Backup provides recovery points and must be tested.
Q2. What is replication lag? Delay between a change on the primary and its visibility/application on a replica.
Q3. How do you troubleshoot replication lag? Check network, primary write volume, replica CPU/disk I/O, replication process, WAL/oplog throughput, long-running queries, storage and errors.
Q4. What is RPO and RTO? RPO is the acceptable data-loss window; RTO is the target time to restore service.
Experience boundary: The architecture documents show MongoDB/PostgreSQL dependencies, but they do not establish the exact replication topology, failover tool, backup schedule or RPO/RTO. Confirm those with the database team before describing them as Rheem production facts.

PART L – CV-listed tools: basic interview knowledge
24. Azure DevOps
A Microsoft platform for Repos, Boards, Pipelines, Artifacts and test management. YAML pipelines define build/deploy stages. Agents execute jobs.
25. ARM templates
Azure Resource Manager templates define Azure resources declaratively in JSON. They support repeatable deployments. Bicep is a higher-level language that compiles to ARM templates.
26. PowerShell
A shell and scripting language often used for Windows administration and automation.
```powershell
Get-Service
Get-Process
Get-EventLog -LogName System -Newest 20
Test-NetConnection example.com -Port 443
```

27. OpenTelemetry (OTel)
A vendor-neutral observability framework for generating, collecting and exporting traces, metrics and logs. The OpenTelemetry Collector receives, processes and exports telemetry.
28. Tempo
Grafana Tempo is a distributed tracing backend. It stores traces and can correlate trace IDs with logs and metrics.
29. Zabbix
An infrastructure monitoring platform using agents, SNMP and other checks. It supports triggers, dashboards, notifications and discovery.
30. New Relic
An observability platform for application performance monitoring, infrastructure, logs, traces and user experience.
31. Ansible
An agentless automation/configuration-management tool commonly using SSH for Linux and WinRM for Windows. Playbooks are written in YAML.
```yaml
- name: Install nginx
  hosts: web
  become: true
  tasks:
    - name: Install package
      apt:
        name: nginx
        state: present
        update_cache: true
```

32. Chef and Puppet
Configuration-management platforms used to define and enforce desired system configuration. Chef uses recipes/cookbooks; Puppet uses manifests/modules and a declarative model.
33. ELK Stack and Splunk
Elasticsearch: search/analytics engine.
Logstash: log ingestion/transformation pipeline.
Kibana: visualization/search UI.
Splunk: platform for ingesting, searching, analyzing and alerting on machine data.
34. Python and Go
Python is widely used for scripting, API automation and tooling. Go is commonly used for cloud-native tools and services. Know variables, loops, functions, error handling, JSON, HTTP APIs and file operations.
35. Agile
An iterative delivery approach using backlogs, sprints, planning, daily stand-ups, reviews and retrospectives. DevOps teams collaborate continuously with development and QA.
36. Security basics
IAM least privilege and role-based access.
TLS in transit and encryption at rest.
Secrets Manager/Parameter Store or approved secret vault.
Rotate credentials and certificates.
Patch base images/hosts and scan vulnerabilities.
Restrict network exposure and audit access.
GDPR/SOC 2 are compliance/privacy frameworks; understand their purpose, but do not claim compliance ownership without experience.
37. AWS WAF and Shield
WAF filters HTTP(S) requests using rules such as IP, rate and managed rule groups. Shield provides DDoS protection, with Standard and Advanced offerings.
38. DynamoDB and Aurora Serverless
DynamoDB is a managed NoSQL key-value/document database. Aurora Serverless is an Aurora deployment option that adjusts database capacity according to workload/configuration.
39. GitOps – Argo CD and Flux
GitOps keeps desired application/cluster configuration in Git. A controller continuously reconciles actual cluster state with the declared desired state. Argo CD and Flux are Kubernetes GitOps tools.
40. InSpec and Terraform Validate
terraform validate checks Terraform configuration syntax and internal consistency. InSpec is a compliance/automated testing framework used to validate infrastructure and system configuration against policies.
41. AWS Cost Explorer
A service for viewing, analyzing and forecasting AWS costs and usage. Use tags, filters, cost categories and budgets to identify trends and cost drivers.

PART M – Deployment, upgrade, rollback and production change
42. Standard application deployment flow
Approved change request and release window.
Confirm application/version, artifact/image tag and release notes.
Review dependencies, configuration, secrets and compatibility.
Confirm backup/snapshot and rollback plan where relevant.
Validate target infrastructure capacity and health.
Deploy through the approved CI/CD pipeline or release procedure.
Monitor rollout and readiness/health checks.
Run smoke tests: login, key API, database connectivity, critical user journey.
Monitor error rate, latency, CPU/memory, logs and synthetic tests.
Communicate completion and continue heightened monitoring.
43. Application upgrade checklist
Before upgrade
Confirm current and target versions.
Read release notes and breaking changes.
Check runtime/OS/container compatibility.
Check database schema and migration compatibility.
Check API contract compatibility with dependent services.
Confirm maintenance window and business approval.
Take required backup/snapshot and validate restore process.
Confirm rollback path and responsible owners.
Capture baseline metrics.
During upgrade
Follow rolling/blue-green/canary method where supported.
Upgrade one safe unit at a time.
Watch readiness, restarts, error rates and latency.
Check database migrations and dependency health.
Stop/pause if error budget or health criteria are breached.
After upgrade
Validate version and service health.
Run smoke/functional tests.
Confirm logs, metrics, synthetic checks and RUM.
Monitor for an agreed period.
Update change ticket, runbook and release notes.
44. Rolling, blue-green and canary deployments
Rolling: replace instances/pods gradually while maintaining service capacity.
Blue-green: run old and new environments side by side and switch traffic after validation.
Canary: send a small percentage of traffic to the new version, validate, then increase gradually.
45. Rollback interview answer
“If post-deployment monitoring shows a critical increase in errors, failed health checks, or user impact, I first confirm the release correlation and business impact. I inform the release owner and incident stakeholders, then follow the approved rollback plan—such as reverting to the previous image/chart version or switching traffic back to the previous environment. After rollback, I verify service health and key user journeys, monitor metrics and logs, and document the failure for RCA. Database rollback needs special care because schema/data changes may not be safely reversible.”

PART N – Troubleshooting scenario bank
46. Application is slow but CPU and memory are normal
Check application latency, request rate, error rate, DB query latency, connection pools, locks, external API response, network, thread pools, queue depth and recent deployments. CPU/memory normal does not mean the application is healthy.
47. Kubernetes Pod is Running but application is unavailable
Running does not always mean Ready. Check readiness probe, service endpoints, ingress, port/targetPort, network policy, app listener, logs and dependencies.
kubectl get pod -o wide
kubectl describe pod <pod>
kubectl get endpoints <service>
kubectl get ingress
48. Website returns 502 behind Nginx
Check Nginx error log, upstream app status, upstream host/port, connectivity, socket permissions, app logs and health endpoint. Confirm whether the issue began after a deployment/config change.
49. API returns 504
Find which hop times out: client, CDN, API Gateway, load balancer, ingress, application or database. Correlate request IDs and traces. Check upstream latency and timeout configuration.
50. Database connections exhausted
Check active sessions, pool settings, long-running queries, connection leaks, traffic spike and DB max connections. Avoid simply increasing max connections without checking database capacity.
51. EKS nodes show DiskPressure
Check node filesystem and container image/log usage, ephemeral storage, unused images, log rotation and workload requests/limits. Identify the source before cleaning. Check kubelet eviction events and node condition.
52. Sudden increase in MQTT queue depth
Compare publish rate, consume rate, dropped messages, consumer health, restarts, memory, network and downstream DB/API latency. Check maintenance/restarts and traffic spikes. Engage platform/application L3 with timestamped evidence.
53. Certificate expired
Confirm certificate chain, hostname/SAN, expiry, load balancer/ingress binding, secret/config update and renewal process. Validate after rotation from the client path. DigiCert is listed as the public CA provider in the 2026 Rheem architecture inventory; exact certificate ownership/renewal automation should be confirmed.
54. AWS cost suddenly increased
Use Cost Explorer to group by service, region, usage type and tags. Compare to deployment/traffic changes. Check EC2/EKS scaling, NAT/data transfer, logs, snapshots, S3 storage, idle resources and serverless invocation volume. Propose changes with workload/availability impact considered.

PART O – JD Good-to-have / Nice-to-have rapid revision
55. Good-to-have topics
Ansible/Chef/Puppet: configuration management and repeatable server configuration.
Python/Bash/Go: automation and operational scripting.
Jenkins/GitLab CI/CircleCI/GitHub Actions: CI/CD automation platforms.
ELK/Splunk: centralized log search, analysis and alerting.
Lambda/API Gateway: event-driven serverless compute and managed API front door.
Database administration: backups, restore, access, performance, replication and maintenance.
IAM/encryption/compliance: least privilege, encryption at rest/in transit, auditability.
Performance testing: load, stress, spike and soak testing; identify bottlenecks.
Cost Explorer: service/usage/cost analysis and forecasting.
56. Nice-to-have topics
CKA: Kubernetes administrator certification.
CKAD: Kubernetes application developer certification.
AWS/Azure/GCP certifications: cloud architecture/operations knowledge validation.
WAF/Shield: web application filtering and DDoS protection.
DynamoDB/Aurora Serverless: managed NoSQL and serverless relational database options.
InSpec/Terraform Validate: infrastructure compliance testing and configuration validation.
Flux/Argo CD: GitOps continuous delivery/reconciliation tools.

PART P – Interview answer templates
57. “What is your production troubleshooting approach?”
“I follow a structured approach: first I confirm the alert and customer impact, then identify the affected service and time window. I correlate metrics, logs and traces, check recent deployments or infrastructure changes, and isolate the failing dependency. I coordinate with the owning team, apply an approved mitigation, validate recovery, communicate updates and document the incident and preventive actions.”
58. “What is your role during a P1?”
“I take ownership of incident coordination as NOC Commander. I initiate the War Room, bring in L2/L3 and relevant application/platform teams, maintain the incident timeline, ensure stakeholder updates, coordinate mitigation and recovery, and prepare the RCA with follow-up actions.”
59. “How do you avoid false alerts?”
“I review the metric, threshold, evaluation window, missing-data behavior, recovery condition and environment tags. I correlate alerts with actual service impact and tune thresholds based on baseline and historical behavior. I avoid suppressing a real signal simply to reduce alert volume.”
60. “How do you handle a change that causes an outage?”
“I confirm the change and impact, engage the change/release owner, follow the incident process, and use the approved rollback or mitigation plan. Once service is stable, I preserve logs and timelines, compare pre/post-change behavior, and document root cause and preventive actions.”
61. “What if you do not know a technology?”
“I have not independently implemented that specific technology in production yet. However, I understand its purpose and architecture. I would review the official deployment/configuration standards, validate in a non-production environment, and follow change control before production use.”

PART Q – Last-minute interview revision checklist
Before the interview, make sure you can explain these without reading:
Your introduction and actual experience timeline.
RheemConnect multi-cloud architecture: AWS + GCP + ClearBlade.
Difference between application, adapter, portal, API and database.
Metrics vs logs vs traces vs synthetic monitoring.
Datadog alert validation and dashboard investigation.
Rheem P1 SOP: 5-minute validation, War Room, Status.io, bridge, RCA, stability check.
MQTT queue depth / dropped messages troubleshooting.
Jira round-robin ticket assignment.
Jira duplicate/similar ticket parent-child automation.
Docker image/container, Dockerfile, volumes, networks and logs.
Kubernetes Pod, Deployment, Service, Ingress, requests/limits, Pending and CrashLoopBackOff.
Helm chart structure, values, release, upgrade and rollback.
AWS EC2, VPC, IAM, S3, ALB, EKS, Lambda, API Gateway, CloudFront.
Terraform provider/resource/module/state/plan/apply.
Jenkins pipeline and deployment stages.
IIS, Apache and Nginx basics; 502/503/504 troubleshooting.
MongoDB/PostgreSQL operational checks and replication basics.
Deployment, upgrade, smoke test, monitoring and rollback.
Honest distinction between hands-on experience and conceptual knowledge.
Source notes
This study guide uses the supplied Rheem documents:
RheemConnect System Architecture Components (published Sep 24, 2025) – component inventory and architecture diagram.
2026 Architecture Components (updated May 10, 2026) – revised component inventory and platform services.
SOP: Major Incident & WAR Room Step-by-Step Flow for NOC Commander – incident sequence and MQTT example.
Jira Automation: Shift-Wise Team Ticket Distribution [Round Robin Logic] – NOC shift assignment workflow.
Jira Automation: Link Similar Tickets to Parent & Auto-Close – JQL lookup, parent/child linking and transitions.
Create Synthetic Monitor for MyRheem – screenshot-based Jira ticket; exact monitor configuration should be checked in Jira.
The guide also includes general DevOps interview knowledge for the CV technologies and the Blobstation DevOps Engineer JD. General best-practice examples are study material and should not be presented as proof that the same configuration exists in Rheem production.
