# AWS Services Monitoring

!!! info "Prerequisites"
    This section assumes familiarity with [Connectivity Within AWS](../connectivity/within-aws.md), [Load Balancing](../application-networking/load-balancing.md), and [Hybrid & Multi-Cloud](../connectivity/hybrid-multicloud.md). Review those topics first if you're new to AWS networking fundamentals.

Monitoring network traffic (covered in [Internal Traffic](internal-traffic.md) and [External Traffic](external-traffic.md)) tells you what's flowing through your network. Monitoring the networking *services themselves* tells you whether the infrastructure carrying that traffic is healthy. A Transit Gateway with blackhole drops, a NAT gateway exhausting its port allocation, or a Direct Connect connection flapping between states — these are service-level failures that traffic monitoring alone won't catch until users are already affected.

This page focuses on the operational health of AWS networking services: the CloudWatch metrics that matter, the alarms you should configure from day one, and the automation patterns that turn monitoring signals into remediation actions. The goal is to detect degradation in the networking plane before it becomes an outage, and to respond automatically where possible.

Service monitoring in a multi-account AWS environment requires a deliberate architecture. Metrics live in the account that owns the resource, but the networking team needs a unified view across all accounts and Regions. The patterns here assume a centralized monitoring account with cross-account CloudWatch dashboards and a shared EventBridge bus for networking events.

![Service monitoring stack showing networking service metrics (Transit Gateway, NAT gateway, Direct Connect, VPN, ALB, NLB, Network Firewall, Route 53, VPC Lattice) feeding into a centralized monitoring account (CloudWatch metrics, alarms, dashboards) which triggers automated response (EventBridge, SNS, Lambda, Incident Manager)](../assets/observability/service-monitoring-stack.png)
/// caption
Service monitoring stack — [Drawio Source](../assets/observability/service-monitoring-stack.drawio)
///

## Critical metrics by service

Not all CloudWatch metrics deserve an alarm. The table below identifies the metrics that signal real operational problems — the ones you should alarm on from day one, before the first production workload routes through the service.

### Transit Gateway

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `PacketDropCountBlackhole` | Traffic is being sent to a route that leads nowhere. Indicates a missing or misconfigured route table entry. | > 0 for 2 consecutive periods |
| `PacketDropCountNoRoute` | No matching route exists for the destination. Often caused by missing route propagation or a detached attachment. | > 0 for 2 consecutive periods |
| `PacketDropCountNoPolicy` | Traffic arrived on an attachment associated with a policy table but matched no rule, so it was dropped. Almost always a missing catch-all rule. | > 0 for 2 consecutive periods |
| `BytesIn` / `BytesOut` | Baseline throughput. Sudden drops indicate connectivity loss; sustained growth signals capacity planning needs. | Anomaly detection band (2 standard deviations) |
| `AttachmentCount` | Track attachment growth against the per-Region quota (default 5,000). | > 80% of quota |

### NAT gateway

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `ErrorPortAllocation` | The NAT gateway has run out of [connections per IPv4 address per destination](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html) (IP, port, protocol). New connections fail. | > 0 for 1 period |
| `PacketsDropCount` | Packets dropped due to NAT gateway processing limits. Indicates the gateway is overwhelmed. | > 0 sustained over 3 periods |
| `ActiveConnectionCount` | Tracks connection table utilization. Useful for capacity planning and detecting connection leaks. | Anomaly detection or > 80% of expected baseline |
| `BytesOutToDestination` | Data processing volume directly correlates with cost. Unexpected spikes indicate misconfigured routing or data exfiltration. | Anomaly detection band |
| `ConnectionEstablishedCount` | Rate of new connections. Sudden spikes may indicate scanning or misconfigured retry logic. | Anomaly detection band |

***Key insight:*** *`ErrorPortAllocation` is the single most critical NAT gateway metric. When it fires, connections are already failing. Alarm on it immediately and consider multiple NAT gateways or destination diversification.*

### Direct Connect

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `ConnectionState` | Binary: the physical connection is up or down. State changes indicate fiber cuts, router failures, or maintenance events. | State != 1 (up) for 1 period |
| `VirtualInterfaceBgpStatus` | Per-VIF BGP session state, 1 up / 0 down. The physical connection can be up while the BGP session is down, so this is distinct from `ConnectionState`. | != 1 for 1 period |
| `VirtualInterfaceBgpPrefixesAccepted` | Tracks inbound prefix use against the VIF allocation. Approaching the allocation risks a BGP session failure; a drop means routes were withdrawn while the session stayed up. | Approaches the VIF allocation, drops below baseline, or leaves the anomaly detection band |
| `VirtualInterfaceBgpPrefixesAdvertised` | Prefixes AWS advertises to the peer. A drop points at a change on the AWS side, such as a detached attachment or a removed VPC association. | Drop below baseline, or anomaly detection band |
| `VirtualInterfaceBpsEgress` / `VirtualInterfaceBpsIngress` | Per-VIF throughput. Use it to project how traffic redistributes when one VIF path fails and to detect unexpected imbalance between equal ECMP paths, following the [failure-state capacity design](../connectivity/hybrid-multicloud.md#size-capacity-for-the-failure-state). | Projected post-failure utilization exceeds the design ceiling, or equal paths become unexpectedly imbalanced |
| `ConnectionBpsEgress` / `ConnectionBpsIngress` | Aggregate connection throughput. Compare it with the capacity that remains after the required connection or location failure. | Projected post-failure utilization exceeds the design ceiling |
| `ConnectionLightLevelTx` / `ConnectionLightLevelRx` | Optical signal strength. Degrading light levels predict physical failures before they happen. | Outside acceptable dBm range for the optic type |

### Site-to-Site VPN

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `TunnelState` | Binary: the IPsec tunnel is up or down. Each VPN connection has two tunnels for redundancy. | Either tunnel state = 0 for 2 consecutive periods |
| `TunnelDataIn` / `TunnelDataOut` | Per-tunnel throughput. Asymmetric traffic may indicate a routing problem or a failed tunnel with traffic on the remaining one. | Anomaly detection; alert on zero traffic when traffic is expected |

***Key insight:*** *Alarm when a single tunnel goes down, not just when both are down. A single-tunnel failure means you're running without redundancy — the next failure is an outage.*

### Application Load Balancer

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `HealthyHostCount` | Tracks how many targets are passing health checks. A declining count means capacity is shrinking. | < expected minimum per target group |
| `UnHealthyHostCount` | Targets failing health checks. Non-zero means something is wrong with the application or its dependencies. | > 0 sustained over 2 periods |
| `HTTPCode_ELB_5XX_Count` | Errors generated by the ALB itself (not the targets). Indicates ALB-level issues like capacity exhaustion or no healthy targets. | > 0 sustained over 3 periods |
| `TargetResponseTime` | P99 latency from the ALB to targets. Degradation here affects every request. | Anomaly detection or > SLA threshold |
| `RejectedConnectionCount` | Connections rejected because the ALB hit its maximum connections. Indicates undersized subnets or a traffic spike beyond ALB scaling. | > 0 for 1 period |
| `RequestCount` | Baseline traffic volume. Useful for anomaly detection and correlating with other metrics. | Anomaly detection band |

### Network Load Balancer

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `HealthyHostCount` / `UnHealthyHostCount` | Same as ALB — tracks target availability. | Same thresholds as ALB |
| `TCP_ELB_Reset_Count` | TCP resets generated by the NLB (not targets). Indicates idle timeout mismatches or connection tracking issues. | Anomaly detection; sustained increase |
| `ProcessedBytes` | Total throughput. Correlates directly with cost and capacity utilization. | Anomaly detection band |
| `NewFlowCount` | Rate of new TCP/UDP flows. Sudden spikes may indicate DDoS or misconfigured clients. | Anomaly detection band |
| `UnHealthyHostCount` (per Availability Zone) | Per-AZ health. Critical when cross-zone load balancing is off (NLB default). | > 0 in any single Availability Zone |

### AWS Network Firewall

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `DroppedPackets` | Packets explicitly dropped by firewall rules. Expected in normal operation, but sudden spikes indicate either an attack or a rule misconfiguration blocking legitimate traffic. | Anomaly detection band |
| `PassedPackets` | Packets allowed through. A sudden drop to zero means traffic isn't reaching the firewall (routing issue) or the firewall is down. | < baseline for 2 periods |
| `ReceivedPackets` | Total packets entering the firewall. Baseline for capacity planning. | Anomaly detection band |
| `Packets` (per rule group) | Per-rule-group hit counts. Identifies which rules are active and whether new rules are matching as expected. | Monitor for zero hits on rules expected to match |

### Route 53 Resolver

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `InboundQueryVolume` | DNS queries arriving from on-premises or peered networks. Spikes may indicate DNS amplification or misconfigured resolvers. | Anomaly detection band |
| `OutboundQueryVolume` | DNS queries forwarded to on-premises or external resolvers. Drops indicate forwarding rule issues. | < baseline for 3 periods |
| `FirewallRuleGroupQueryVolume` | Queries evaluated by DNS Firewall rules. Tracks DNS-layer security enforcement. | Monitor for expected baseline |

### VPC Lattice

VPC Lattice publishes [CloudWatch metrics](https://docs.aws.amazon.com/vpc-lattice/latest/ug/monitoring-cloudwatch.html) to the `AWS/VpcLattice` namespace. Dimensions separate VPC Lattice service metrics from VPC resource metrics.

#### Services

Reported per service and per target group.

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| `TotalRequestCount` | Requests to the service. Baseline for capacity and cost tracking. | Anomaly detection band |
| `HTTPCode_4XX_Count` | Client errors. Elevated counts indicate API contract issues or auth failures. | Anomaly detection band |
| `HTTPCode_5XX_Count` | Server errors. Direct indicator of backend health problems. | > threshold for 2 periods |
| `RequestTime` | Request time in milliseconds (use `Average` or a percentile). Degradation affects every consumer of the service. | > SLA threshold or anomaly detection |

#### VPC resources

Owner metrics go only to the account that owns the resource gateway. Consumer metrics go only to the account that owns the resource endpoint, service-network endpoint, or service network VPC association.

| Side | Metric | Why it matters | Alarm condition |
| --- | --- | --- | --- |
| Owner | `PortAllocationErrors` (`Sum`) | Connections the gateway couldn't establish for lack of a source port. Usually means it needs more IPv4 addresses per ENI or more Availability Zones. | > 0 for 1 period |
| Owner | `PacketsDropped` (`Sum`) | Packets the gateway dropped. A sustained rise can mean the resource is unhealthy or unreachable. | Sustained increase over 3 periods |
| Owner | `ActiveFlows` (`Average` or `Maximum`) | Tracked flows, idle ones included. Leading indicator against the capacity you sized for. | Compare against sized capacity, per resource configuration and Availability Zone |
| Consumer | `NewFlows` (`Sum`) | New connections to the resource. A drop to zero catches an unreachable resource before the application does. | Drop to zero, always-on consumers only (see below) |
| Consumer | `PacketsDropped` (`Sum`) | Packets dropped on the path to the resource. A sustained rise points to a connectivity issue between consumer and resource. | Sustained increase over 3 periods |

* **Metrics are reported only for minutes with traffic.** An unreachable resource sends no data points, so a `NewFlows` alarm fires only if missing data is treated as breaching, which also fires during idle periods. Use it only for consumers with constant traffic.
* **Aggregates hide the constraint.** The connection limit applies per destination IP, so watch `ActiveFlows` per resource configuration and Availability Zone, not gateway-wide. A group configuration reports the sum of its children, and dimension sets can't be combined (for example, gateway with service network resource association). Anomaly detection shows deviation from normal, not distance from capacity, so `PortAllocationErrors` is the authoritative signal.

***Key insight:*** *`PortAllocationErrors` can't be fixed in place. IPv4 addresses per ENI and Availability Zones are set at creation, so the remediation is a new gateway with its resource configurations recreated. Alarm on it to plan the replacement, and [size the gateway for growth up front](../connectivity/within-aws.md#size-the-resource-gateway-for-your-connection-volume).*

### Amazon VPC SSE connect

| Metric | Why it matters | Alarm condition |
| --- | --- | --- |
| Link status and peer health (custom, from `GetSseConnect`) | Routes appear only while the account link is `LINKED` and the Region's peer is `HEALTHY`. A peer that leaves `HEALTHY` withdraws that Region's path to the provider, and users who enter through it lose access to private applications. | Link status != `LINKED`, or any Region's peer != `HEALTHY`, for 1 period |
| `BytesIn` / `BytesOut` on the transit gateway SSE connect attachment (`AWS/TransitGateway`) | Confirms user traffic reaches your network from the provider and return traffic leaves it. Zero in one direction points at missing routes or source NAT ranges not allowed by security groups. | Anomaly detection; alert on zero traffic when traffic is expected |

For a Cloud WAN SSE connect attachment, use the bytes received and sent on the attachment details page in the Network Manager console. Link status and peer health are available from the console and the API, not as CloudWatch metrics, so poll `GetSseConnect` on a schedule and publish them as custom metrics. Count learned prefixes against the SSE connect quota as described in [Monitor quotas before you hit them](#monitor-quotas-before-you-hit-them). See [Monitor Amazon VPC SSE connect](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-monitoring.html) for the console views and API operations.

## Best Practices

### Alarm design

#### Alarm on state changes, not just thresholds

Many networking services have binary state metrics (tunnel up/down, connection active/inactive, BGP session established/idle). These deserve state-change alarms, not threshold-based alarms. A VPN tunnel transitioning from up to down is immediately actionable regardless of traffic volume. Configure alarms that trigger on the state value itself (for example, `TunnelState < 1` for 1 evaluation period) rather than waiting for traffic metrics to reflect the failure.

For Direct Connect, monitor `ConnectionState` transitions. For VPN, monitor individual `TunnelState` per tunnel. For ALB/NLB, monitor `HealthyHostCount` dropping below the expected minimum rather than waiting for error rates to climb.

#### Use composite alarms to reduce noise

Individual metric alarms generate noise. A brief spike in `PacketDropCountNoRoute` during a Transit Gateway route table update is expected. A sustained spike combined with increased `ErrorPortAllocation` on a NAT gateway in the same path is a real problem.

[Composite alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html) combine multiple alarm states with AND/OR logic. Configure them to alert only when multiple signals confirm a problem:

* Transit Gateway: `PacketDropCountBlackhole > 0` AND `BytesOut` anomaly (confirms traffic is affected, not just a transient routing update)
* NAT gateway: `ErrorPortAllocation > 0` AND `ActiveConnectionCount` above baseline (confirms the port exhaustion is real load, not a monitoring artifact)
* Load Balancer: `UnHealthyHostCount > 0` AND `HealthyHostCount < minimum` (confirms actual capacity loss, not a single target cycling)

***Key insight:*** *Composite alarms are the difference between a monitoring system that gets ignored and one that gets acted on. Every alert that fires without requiring action trains your team to ignore alerts.*

#### Use anomaly detection instead of static thresholds

Static thresholds require constant tuning as traffic patterns change. CloudWatch [anomaly detection](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Anomaly_Detection.html) builds a model of expected behavior and alerts when metrics deviate from the learned pattern. This is particularly effective for:

* `BytesIn`/`BytesOut` on Transit Gateway and NAT gateway (traffic follows daily/weekly patterns)
* `RequestCount` on ALB and `TotalRequestCount` on VPC Lattice (application traffic has predictable cycles)
* `NewFlowCount` on NLB (connection rates correlate with business activity)

Anomaly detection costs the same as a standard alarm but adapts automatically to traffic growth, seasonal patterns, and baseline shifts. Use a band width of 2 standard deviations for most networking metrics — tight enough to catch real anomalies, loose enough to avoid false positives during normal variance.

#### Monitor quotas before you hit them

Every networking service has quotas. Hitting a quota silently — no new VPN connections, no additional Transit Gateway attachments, no more NAT gateway elastic IPs — causes failures that look like service issues but are actually capacity limits.

Use [AWS Service Quotas](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html) integration with CloudWatch to alarm at 80% utilization. Base each alarm on the quota applied to that account and Region: adjustable quotas can differ from the service defaults, while fixed limits remain in the service documentation.

| Service | Quotas to monitor |
| --- | --- |
| Transit Gateway | Attachments per transit gateway; total combined routes across all route tables; routes received from and advertised to each Connect peer |
| NAT gateway | NAT gateways per Availability Zone |
| Site-to-Site VPN | Connections per gateway; routes received from and advertised to each customer gateway |
| AWS Cloud WAN | Routes per core network; routes received from and advertised to each VPN, Connect peer, and Direct Connect gateway attachment |
| Direct Connect | Virtual interfaces per connection; prefixes received and advertised per BGP session and gateway association |
| Application Load Balancer | Rules per load balancer |
| Network Load Balancer | Targets per target group |
| AWS Network Firewall | Rule groups per firewall policy |
| Amazon VPC SSE connect | Prefixes per SSE connect, counted from `GetSseConnectRoutes`; prefixes advertised through all attachments on the same SSE connect count together |

Hybrid route counts need extra attention because not all of them have a direct quota metric. For Direct Connect, alarm on `VirtualInterfaceBgpPrefixesAccepted` and `VirtualInterfaceBgpPrefixesAdvertised` for each VIF and `IpAddressFamily`; exceeding the inbound prefix allocation takes the VIF's BGP session down.

For Transit Gateway, count routes with `SearchTransitGatewayRoutes`. For Cloud WAN, use `list-core-network-routing-information`, which reports the routing database before routing policy is applied, and verify final advertisements from the receiving peer's BGP view. Publish these counts as custom metrics and alarm at 80% of the applicable limit.

When route capacity approaches its limit, reduce it through [routing policy](../connectivity/within-aws.md#apply-routing-policies-at-network-boundaries), a [hierarchical address plan](../foundation/cidr.md#allocate-contiguously-for-route-summarization), or a separate [hybrid routing domain](../connectivity/within-aws.md#think-of-segments-as-routing-domains-not-environments). A quota increase is not available for every limit, so the alarm must leave time for an architectural change.

### Multi-account monitoring architecture

#### Deploy a centralized monitoring account

In a multi-account environment, networking resources are distributed across shared-services accounts, workload accounts, and connectivity accounts. The networking team needs a single pane of glass.

Use [CloudWatch cross-account observability](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html) to designate a monitoring account that can view metrics, logs, and traces from all source accounts. Configure this at the AWS Organizations level so new accounts are automatically enrolled.

Enroll every account that owns networking resources, not only the networking account. Metrics land in the account that owns the resource, which is often not the account that owns the network. For example, VPC Lattice resource metrics go to the accounts that own the resource gateway and the consumer endpoints, not to the service network owner, so a central team that owns only the service networks sees nothing without them.

The monitoring account hosts:

* Cross-account dashboards showing all networking service health
* Centralized alarms that evaluate metrics from any source account
* EventBridge rules that aggregate networking events from all accounts

#### Build cross-Region dashboards for the networking team

A single CloudWatch dashboard can display metrics from multiple Regions. Build dashboards organized by service type, not by account or Region:

* **Transit Gateway dashboard**: all TGW metrics across all Regions, with per-attachment drill-down
* **Hybrid connectivity dashboard**: all Direct Connect and VPN metrics, showing connection state and utilization
* **Load balancer dashboard**: ALB and NLB health across all workload accounts
* **DNS dashboard**: Route 53 Resolver query volumes and DNS Firewall activity

Each dashboard should show the last 3 hours by default with the ability to zoom to 1 week for trend analysis.

***Key insight:*** *Organize dashboards by networking concern (connectivity health, capacity, security), not by AWS account or Region. The networking team thinks in terms of paths and services, not account boundaries.*

### IPv6 monitoring considerations

#### Monitor dual-stack metrics separately

Several networking services report metrics that differ between IPv4 and IPv6 traffic paths. When running dual-stack:

* **ALB/NLB**: Monitor `IPv6ProcessedBytes` and `IPv6RequestCount` separately from their IPv4 counterparts. A failure in the IPv6 path won't show up in aggregate metrics if IPv4 traffic dominates.
* **NAT gateway**: NAT64 metrics (`BytesOutToDestination` for IPv6-to-IPv4 translation) track a different failure mode than standard NAT. Monitor both paths.
* **VPC Lattice**: VPC Lattice metrics have no IP address family dimension, so an IPv6-specific failure on a dual-stack service network or resource gateway does not show up separately in CloudWatch. Use access logs, which record the source and target IP addresses of each request or connection, to break traffic down by address family. `PortAllocationErrors` on a resource gateway usually reflects IPv4 sizing (the number of IPv4 addresses per ENI), while IPv6 addresses on a resource gateway are assigned automatically and are not sized.

#### Configure IPv6-specific health checks

For services that support IPv6 health checks (ALB, NLB), configure health checks over both protocols when targets are dual-stack. An IPv4 health check passing doesn't guarantee the IPv6 path is functional — different security groups, NACLs, or routing may apply to each address family.

### Cost-effective monitoring

#### Use metric math to reduce alarm count

CloudWatch charges per alarm per month. Instead of creating individual alarms for every NAT gateway or every Transit Gateway attachment, use [metric math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html) to aggregate:

* Sum `ErrorPortAllocation` across all NAT gateways in a Region into a single alarm
* Calculate the ratio of `UnHealthyHostCount` to total targets across all target groups
* Compute `PacketDropCountBlackhole + PacketDropCountNoRoute` as a single "routing failures" metric

This reduces alarm count (and cost) while maintaining coverage. Create per-resource alarms only for the most critical individual resources (primary Direct Connect connections, production ALBs).

#### Understand the cost model

| CloudWatch component | Pricing consideration |
| --- | --- |
| Standard metrics | Free (included with the service) |
| Custom metrics | Per-metric/month (tiered — see [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)) |
| Alarms (standard) | Per-alarm/month |
| Alarms (high-resolution) | Per-alarm/month (higher than standard) |
| Anomaly detection alarms | Per-alarm/month |
| Composite alarms | Per-alarm/month (highest alarm tier) |
| Dashboards | Per-dashboard/month (first 3 free) |
| Cross-account observability | No additional charge for metrics |

For a typical multi-account networking setup with dozens of alarms, several dashboards, and anomaly detection alarms, CloudWatch costs are negligible compared to the networking services themselves — but worth understanding to avoid surprise bills from over-instrumentation with custom metrics.

#### Prefer built-in metrics over custom metrics

Every networking service publishes metrics to CloudWatch at no additional cost. Before building custom metrics with Lambda functions or CloudWatch agents, verify the built-in metrics don't already cover your need. Custom metrics charge per-metric/month and add up quickly when you're monitoring hundreds of resources across multiple accounts.

### Automated remediation

#### Use EventBridge for automated response

CloudWatch alarms transition states. [EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) captures those transitions and routes them to automated actions. Common networking remediation patterns:

| Trigger | Automated action |
| --- | --- |
| VPN `TunnelState` → 0 on both tunnels | Trigger failover to backup VPN or Direct Connect path |
| NAT gateway `ErrorPortAllocation` > 0 | Scale out by provisioning additional NAT gateways and updating route tables |
| VPC Lattice resource gateway `PortAllocationErrors` > 0 | Notify the gateway owner and open a planned replacement. A resource gateway cannot scale out in place, so do not attach scale-out automation to this alarm |
| ALB `HealthyHostCount` < minimum | Trigger Auto Scaling step scaling or notify on-call |
| Direct Connect `ConnectionState` → down | Update Route 53 health checks to failover to VPN backup |
| Transit Gateway `PacketDropCountBlackhole` > 0 | Run diagnostic Lambda to identify the affected route and notify |
| Network Firewall `DroppedPackets` spike | Capture packet samples and create incident ticket |

#### Design health checks for networking services

Beyond CloudWatch metrics, active health checking validates end-to-end path availability. Design synthetic checks that probe the networking layer:

* **VPN path validation**: Lambda in the VPC sends ICMP or TCP probes through the VPN tunnel to an on-premises endpoint every 60 seconds. Failure triggers an alarm independent of the `TunnelState` metric (which only reflects IKE/IPsec state, not actual data-plane forwarding).
* **NAT gateway validation**: Lambda in a private subnet makes an HTTPS request to an external endpoint. Failure indicates NAT gateway or internet gateway issues.
* **Transit Gateway path validation**: Lambda in spoke VPC A sends a request to a known endpoint in spoke VPC B through the Transit Gateway. Validates routing, not just attachment state.
* **Direct Connect path validation**: On-premises probe sends traffic to a known VPC endpoint. Validates the full path including BGP routing, not just the physical connection state.

For hybrid and inter-Region paths, Network Synthetic Monitor provides managed probes without custom Lambda code and publishes a network health indicator that attributes degradation to the AWS network. See [Network Performance Monitoring](network-performance.md) for when to use it instead of a custom check.

***Key insight:*** *CloudWatch metrics tell you the service is healthy. Synthetic health checks tell you the path works end-to-end. You need both — a healthy service with broken routing still means an outage.*

## Combining service monitoring with other services

| Combination | Service monitoring provides | Other service provides |
| --- | --- | --- |
| **Service monitoring + VPC Flow Logs** | Health state of networking services (up/down, error rates, capacity) | Actual traffic patterns, source/destination pairs, accepted/rejected flows |
| **Service monitoring + AWS CloudTrail** | Runtime operational metrics | API-level audit trail (who changed what configuration and when) |
| **Service monitoring + AWS Network Manager** | Per-service metric alarms and dashboards | Topology visualization and route analysis across the global network |
| **Service monitoring + AWS Health Dashboard** | Your resource-specific metrics and alarms | AWS-side service events, maintenance notifications, and regional issues |
| **Service monitoring + Amazon DevOps Guru** | Explicit alarm thresholds and anomaly bands you define | ML-driven anomaly detection across related resources that you didn't explicitly instrument |
| **Service monitoring + Network Synthetic Monitor** | Resource metrics that locate a fault on the Transit Gateway or Direct Connect resource | Path-level round-trip time, packet loss, and AWS-side attribution (see [Network Performance Monitoring](network-performance.md)) |
| **Service monitoring + AWS Trusted Advisor** | Real-time operational health | Periodic checks for quota utilization, security, and cost optimization |
| **Service monitoring + Notifications** | Metric collection and alarm evaluation | Alert routing, escalation, and on-call integration (see [Notifications](notifications.md)) |

## Documentation

<div class="grid cards" markdown>

*   :material-file-document: **CloudWatch cross-account observability**

    ---

    Set up a centralized monitoring account to view metrics, logs, and traces across your AWS Organization.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Unified-Cross-Account.html)

*   :material-file-document: **CloudWatch anomaly detection**

    ---

    Configure ML-based anomaly detection alarms that adapt to changing traffic patterns without manual threshold tuning.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Anomaly_Detection.html)

*   :material-file-document: **CloudWatch composite alarms**

    ---

    Combine multiple alarm states into a single composite alarm to reduce noise and alert only on confirmed problems.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html)

*   :material-file-document: **EventBridge rules for CloudWatch alarms**

    ---

    Route alarm state changes to automated remediation actions through EventBridge rules.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-service-event.html)

*   :material-currency-usd: **CloudWatch pricing**

    ---

    Understand the cost model for metrics, alarms, dashboards, and cross-account observability.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/cloudwatch/pricing/)

*   :material-file-document: **AWS Service Quotas**

    ---

    Monitor applied quotas through Service Quotas. Check the service-specific quota pages for fixed route limits: [Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html), [Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html), [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html), and [Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-quotas.html).

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html)

</div>

## Related Observability Pages

* **[Internal Traffic Monitoring](internal-traffic.md)** — Covers VPC Flow Logs and traffic mirroring for understanding what's flowing through your network, complementing the service health view on this page.
* **[External Traffic Monitoring](external-traffic.md)** — Covers monitoring traffic between AWS and the internet, including CloudFront and edge service metrics.
* **[Network Performance Monitoring](network-performance.md)** — Covers path-level performance and attribution with Network Synthetic Monitor, Network Flow Monitor, and Internet Monitor, which service metrics cannot provide.
* **[Notifications](notifications.md)** — Covers alert routing, escalation policies, and integration with incident management tools. Service monitoring generates the signals; notifications deliver them to the right people.

**Relationship to other sections:**

* **[Connectivity Within AWS](../connectivity/within-aws.md)**: Covers the Transit Gateway, Cloud WAN, and VPC Peering services that this page monitors.
* **[Hybrid & Multi-Cloud](../connectivity/hybrid-multicloud.md)**: Covers Direct Connect and Site-to-Site VPN architecture; this page covers their operational monitoring.
* **[Load Balancing](../application-networking/load-balancing.md)**: Covers ALB, NLB, and GWLB architecture and best practices; this page covers their health metrics and alarms.
