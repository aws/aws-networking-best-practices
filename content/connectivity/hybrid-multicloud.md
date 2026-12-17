# Hybrid and Multi-Cloud Connectivity

!!! info "Prerequisites"
    This section assumes familiarity with [Amazon VPC](../foundation/vpc.md), [CIDR Planning](../foundation/cidr.md), [AWS Organizations](../foundation/organizations.md), and the [Within AWS connectivity](within-aws.md) services (AWS Transit Gateway and AWS Cloud WAN in particular). Review those topics first if you're new to AWS networking fundamentals.

Connecting AWS to networks outside AWS covers two distinct concerns, and the right answer is rarely a single service. **Hybrid connectivity** brings on-premises data centers and branch offices to AWS through private circuits, encrypted VPN, or SD-WAN overlays. **Multi-cloud connectivity** connects AWS to other public clouds for workloads that span providers.

![Hybrid and multi-cloud overview showing three concerns: Hybrid Connectivity (Direct Connect, AWS Interconnect - last mile, Site-to-Site VPN, SD-WAN), Multi-Cloud Connectivity (AWS Interconnect - multicloud, Partner-based), and Client Communication (Client VPN, Verified Access)](../assets/connectivity/hybrid-overview.png)
/// caption
Hybrid and multi-cloud overview — [Drawio Source](../assets/connectivity/hybrid-overview.drawio)
///

For on-premises connectivity, [AWS Direct Connect](https://aws.amazon.com/directconnect/) delivers private, predictable bandwidth over dedicated circuits and is the foundation for most production hybrid deployments. Where your network provider supports it, [AWS Interconnect - last mile](https://aws.amazon.com/interconnect/lastmile/) provisions that private path as one managed, resilient connection. [AWS Site-to-Site VPN](https://aws.amazon.com/vpn/site-to-site-vpn/) provides encrypted connectivity over the internet, useful when private circuits are not needed or as a complement to Direct Connect for layer-3 encryption. **SD-WAN integration** uses Transit Gateway Connect or AWS Cloud WAN Connect attachments to bring third-party SD-WAN overlays into the AWS network plane.

For multi-cloud, first reduce avoidable cross-cloud movement through application and data placement. For traffic that must cross the boundary, [AWS Interconnect](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) is the recommended option: a managed service that creates a direct, private connection between your AWS VPCs and another cloud provider's networks without requiring cross-connects at a colocation, partner coordination, or manual router configuration. The established alternatives (partner-based Direct Connect cross-connects, or Site-to-Site VPN between clouds) remain valid where AWS Interconnect doesn't yet support your other cloud, but they carry more operational overhead — a Region-pair gap alone is usually solved by extending inside each cloud instead.

Most organizations use more than one of these services simultaneously. The goal is to use each where it provides the most value. For the recommended architecture combining these services, see [Building your hybrid and multi-cloud stack](#building-your-hybrid-and-multi-cloud-stack) at the end of this page.

## Private on-premises connectivity with AWS Direct Connect

[AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html) provides private, dedicated network connectivity between your on-premises network and AWS. Traffic flows over physical circuits provisioned at a Direct Connect location, bypassing the public internet entirely, so bandwidth is predictable, latency is consistent, and data transfer out of AWS is cheaper than over the internet. Direct Connect is the foundation for most production hybrid deployments, and it integrates with every AWS network service that terminates hybrid traffic: virtual private gateways, Transit Gateway, and AWS Cloud WAN.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-fiber: **Dedicated and hosted connections**

    ---

    Dedicated connections at 1 Gbps, 10 Gbps, or 100 Gbps come directly from AWS at a Direct Connect location. Hosted connections at smaller speeds (50 Mbps to 25 Gbps) come from a Direct Connect Partner that has already provisioned capacity into the location.

*   :material-lan: **Virtual interfaces (VIFs)**

    ---

    A single physical connection carries multiple VLAN-tagged virtual interfaces. **Private VIFs** reach VPC resources (via a virtual private gateway or a Direct Connect gateway). **Transit VIFs** reach Transit Gateways or AWS Cloud WAN core networks (via a Direct Connect gateway). **Public VIFs** reach AWS public service endpoints over private links.

*   :material-router-network: **Direct Connect gateway**

    ---

    A globally distributed BGP route reflector. A single Direct Connect gateway associates with virtual private gateways, Transit Gateways, or AWS Cloud WAN core networks across any AWS Region (except China), so one physical connection can reach many Regions without provisioning multiple circuits.

*   :material-transit-transfer: **SiteLink**

    ---

    Routes traffic between two Direct Connect locations over the AWS global backbone without touching an AWS Region. Useful for connecting on-premises sites to each other through the AWS network when that path is shorter or more reliable than your WAN.

*   :material-shield-check: **MACsec encryption**

    ---

    IEEE 802.1AE MACsec encrypts traffic at layer 2 between your router and the AWS Direct Connect router on supported 10 Gbps and 100 Gbps connections. Useful when compliance requires link-layer encryption on the dedicated circuit itself.

*   :material-ip-network: **Dual-stack support**

    ---

    Private, transit, and public VIFs all support IPv4 and IPv6 BGP sessions. Dual-stack is configured per VIF, so you can run IPv4 and IPv6 on the same physical connection.

</div>

### AWS Direct Connect Best Practices

#### Design resiliency across locations and devices

Start with the failure the network must survive, then choose the AWS Direct Connect Resiliency Toolkit model and physical paths that meet it. Maximum resiliency is the default for critical production traffic; high resiliency is reasonable when the surviving connection still meets the workload's availability and capacity needs. Use a single location only when the workload can tolerate losing that location.

| Decision | Recommendation | Why |
| --- | --- | --- |
| **Locations and devices** | Place independent connections on separate AWS devices in more than one Direct Connect location, terminate them on separate on-premises routers, and add carrier diversity where one provider could affect both paths | Connections in one location or on one device share the same failure |
| **Link aggregation groups** | Treat a LAG as one connection for resiliency and use separate connections or LAGs across devices and locations for availability. Set minimum links so the LAG withdraws before its remaining members become overloaded | Every member terminates on the same Direct Connect endpoint, and the default minimum of 0 provides no capacity guardrail; a LAG adds bandwidth, not device or location diversity |
| **Detection and validation** | AWS enables BFD on its side; enable compatible BFD on the on-premises router. Without BFD, route withdrawal falls back to the default [BGP hold timer](https://docs.aws.amazon.com/directconnect/latest/UserGuide/bgp-specific-settings.html) of about 90 seconds. Alarm on `ConnectionState` for every member, and run the Direct Connect failover test before production and after material routing changes | Redundant paths protect the workload only when failures are detected, routes converge, and the surviving path carries traffic |

#### Use AWS Interconnect - last mile where your network provider supports it

[AWS Interconnect - last mile](https://docs.aws.amazon.com/interconnect/latest/userguide/getting-started-lastmile.html) delivers the Direct Connect maximum resiliency design as one managed connection. AWS and your network provider provision four connections across two sites, configure BGP and VLANs, and attach the Interconnect directly to a Direct Connect gateway. It supports IPv4 and IPv6.

Use last mile when your sites already connect to a supported provider in a covered metro, as listed in the [regional availability documentation](https://docs.aws.amazon.com/interconnect/latest/userguide/region-availability.html). Use Direct Connect everywhere else.

Three parts of the design stay yours:

* **First mile:** the [SLA](https://aws.amazon.com/interconnect/sla/) ends at the demarcation point and requires an endpoint in two or more Availability Zones (see [Treat a single Interconnect as the resilient unit](#treat-a-single-interconnect-as-the-resilient-unit)). MACsec runs only between AWS and provider devices, so plan path diversity and encryption from your site into the provider's network.
* **Regional reach:** virtual private gateways and Transit Gateways associate with the Interconnect only in its local Region. AWS Cloud WAN reaches it from any Core Network Edge.
* **Cost:** AWS charges hourly by bandwidth and a [pricing tier](https://aws.amazon.com/interconnect/lastmile/pricing/) set by the metro and the farthest AWS Region attached to the Direct Connect gateway, with no per-GB charge. The provider bills its service separately.

***Key insight:*** *Last mile gives you the AWS side of maximum resiliency as a managed service. The first mile to the provider is still yours to design.*

#### Size capacity for the failure state

Translate workload demand into throughput before choosing connection sizes. Separate recurring traffic, which permanent capacity must carry, from one-time bulk transfers that may justify temporary capacity or migration tooling. Prefer several independent, equal-capacity connections with ECMP over one larger port: a single port remains one capacity failure, while unequal ECMP paths can overload the smaller connection. Advertise the same prefixes with matching BGP attributes across the ECMP paths.

Size the network after removing the connection or location the design must survive, not from normal utilization with every path available. If the requirement includes two independent failures, add independent devices, connections, or locations until the remaining paths can carry peak traffic; extra members inside one LAG do not protect against loss of its shared endpoint.

Set [monitoring](../observability/service-monitoring.md) warning and action thresholds from the projected utilization after the required failure rather than from a fixed percentage of port speed. Review traffic growth early enough to meet provider, port, and location delivery times. If the preferred facility cannot provide the required port capacity, a provider-managed Ethernet or wavelength service can extend the connection from another Direct Connect location.

#### Choose the billing mode by traffic profile and connection type

Direct Connect has two billing modes, and the mode is a design input because it changes what each gigabyte costs. Choose it per connection from the traffic you expect and from whether the connection is dedicated or hosted. See the [Direct Connect pricing](https://aws.amazon.com/directconnect/pricing/) and [flat-rate pricing guide](https://docs.aws.amazon.com/directconnect/latest/PricingGuide/pricing-flat-rate.html) for current rates and what the flat rate includes.

| Dimension | Pay-as-you-go | Flat-rate |
| --- | --- | --- |
| **What you pay** | Port hours plus data transfer out | A fixed hourly rate set by the connection's bandwidth and a pricing tier, with data transfer out from the Regions that the tier covers included |
| **Connection types** | Dedicated and hosted connections. It is the only option for hosted connections | Dedicated connections only. Hosted connections provisioned by a partner aren't eligible |
| **Scope of the setting** | Set per connection, but every connection in one account at one Direct Connect location must use the same mode | Same as pay-as-you-go. A connection can be switched back, with a limited number of mode changes per connection in a rolling period |
| **Fits** | Low or spiky transfer volume, where the port hours dominate | Sustained, high transfer volume out of the Regions that the pricing tier covers, where a predictable monthly cost beats per-GB charges |
| **Watch for** | Data transfer out grows with the workload | Data transfer out from a Region outside the selected tier is billed at standard rates, so the tier must cover the Regions you send from, including Regions reached through a Direct Connect gateway, transit gateway, or Cloud WAN core network. Direct Connect SiteLink transfer isn't covered by any tier |

Flat-rate billing is built around port-pairs: two dedicated ports on different devices, in the same or different locations, with the same port speed and pricing tier, placed in a resiliency group. The second port is included, and the pair gives you device or location redundancy by default, which supports the maximum-resiliency design in [Design resiliency across locations and devices](#design-resiliency-across-locations-and-devices). The effective bandwidth of a port-pair is the capacity of a single connection, not the sum of both ports, so size the pair for the failure state as described in [Size capacity for the failure state](#size-capacity-for-the-failure-state). You can also use flat-rate billing on a single connection if you provide redundancy another way, such as a VPN, but it costs the same as a port-pair at the same bandwidth and tier, so you give up the second port without saving anything.

To choose, estimate monthly data transfer out against the fixed hourly cost, check that the tier covers every Region that sends data over the connection, and confirm that the connection is dedicated and that the other connections in the same account at that location can move to the same mode. Re-evaluate when traffic changes, keeping in mind that mode changes per connection are limited. If the costs are close, the port-pair resiliency and the predictable bill favor flat-rate, and low volume or varying source Regions favor pay-as-you-go.

***Key insight:*** *Pay-as-you-go suits low or spiky volume and is the only option for hosted connections. Flat-rate suits sustained transfer on dedicated connections and comes with port-pair resiliency.*

#### Align Direct Connect gateways with routing domains

A Direct Connect gateway is a globally distributed set of BGP route reflectors outside the data path. It lets VIFs reach associated virtual private gateways, Transit Gateways, or an AWS Cloud WAN core network across Regions without creating a Regional gateway or a Region-specific VIF. Multiple gateways are therefore not an availability mechanism.

Use one Direct Connect gateway when connections share routing ownership and prefix policy, and when their combined VIF allocations and attachment count fit the gateway's current [prefix allocation](https://docs.aws.amazon.com/directconnect/latest/UserGuide/prefix-controls.html) and [attachment quota](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html) dimensions. Every attached VIF consumes part of the gateway's shared prefix pool. Separate gateways when ownership, prefix policy, or either capacity dimension requires an independent boundary.

#### Choose the right VIF type for each workload

Direct Connect offers three VIF types, each suited to a different use case. Picking the right one per workload matters more than defaulting to one type everywhere:

* **Transit VIF** is the default for extending on-premises connectivity to the AWS network at large. Terminating on a Transit Gateway or AWS Cloud WAN core network (via a Direct Connect gateway), a single Transit VIF reaches every VPC the hub routes to, with less VIF sprawl and centralized routing.
* **Private VIF** to a specific VPC makes sense for workloads that justify a dedicated path: sustained high-throughput data transfer or latency-sensitive traffic where the hub's data processing adds overhead you want to avoid, or compliance cases where the workload can't share an attach point.
* **Public VIF** is the right choice for consumption of AWS public service endpoints (for example, Amazon S3 or Amazon DynamoDB) directly over the Direct Connect path.

Most production environments run all three: one or more Transit VIFs as the backbone, Private VIFs for a small number of demanding workloads, and Public VIF where AWS public endpoint traffic is significant (S3 as the most common use case).

#### Use BGP attributes for traffic engineering across multiple Direct Connect paths

When you have multiple Direct Connect connections, BGP attributes and communities let you shape how traffic flows. You set them on the routes you advertise to AWS, and which ones apply depends on the VIF type:

| Attribute | VIF types |
| --- | --- |
| **Local Preference communities** (`7224:7300` high, `7224:7200` medium, `7224:7100` low) — the priority AWS gives each return path | Private, transit |
| **MED** — breaks AS_PATH ties, though AWS advises against relying on it | Private, transit |
| **Scope communities** (`7224:9100` local Region, `7224:9200` continent, `7224:9300` global) — how far AWS propagates your prefixes, not which path wins | Public |
| **AS_PATH prepending** — longer is less preferred, but stripped on a public VIF using a private ASN | All |
| **Longest prefix match** — overrides everything above | All |

Traffic engineering is primarily an on-premises exercise; neither the VIF nor the Direct Connect gateway has configurable BGP policy knobs.

For AWS Cloud WAN deployments, Cloud WAN [routing policies](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html) add an AWS-side control point. You can filter and summarize Direct Connect gateway attachment routes, set BGP attributes on routes received from and advertised to on-premises, and match communities you set on-premises. To match communities, keep in mind the [restrictions](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-cloud-wan.html#bgp-community-support-cloudwan):

* Tag routes with your own ASN. The `7224:*` communities in the table above are consumed by Direct Connect and never reach Cloud WAN.
* When two locations advertise the same prefix, only the best path's communities reach Cloud WAN.
* A summarized route goes back on-premises with no communities, so an on-premises policy that matches the tag stops matching.

Verify the result from the AWS side by [viewing the BGP routes](https://docs.aws.amazon.com/directconnect/latest/UserGuide/bgp-route-visibility.html) on the VIF, where accepted routes show the communities AWS actually received with each prefix.

#### Plan prefix capacity before turn-up { #monitor-bgp-and-vif-metrics-and-verify-the-routes-themselves }

Treat prefix capacity as part of the design, not as an alarm added after migration:

| Step | Practice |
| --- | --- |
| **Summarize** | Advertise aggregates from on-premises instead of every subnet where the address plan permits it. A contiguous allocation reduces BGP and route-table consumption throughout the hybrid path |
| **Allocate** | Each private or transit VIF starts with a default inbound allocation for each address family and has a per-VIF ceiling. On a dedicated connection, that allocation consumes the connection pool; when attached to a Direct Connect gateway, it also consumes the shared gateway pool. Each redundant VIF consumes its own allocation even when it advertises the same routes. Check current values in [Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html) |
| **Match the AWS attachment** | A Transit Gateway association advertises only its configured allowed prefixes, and that list has its own quota. A [Cloud WAN gateway attachment](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-cloud-wan.html) has no allowed-prefix list: it advertises the associated segment's prefixes, subject to its advertised-route quota and any Cloud WAN routing policy |
| **Validate** | At turn-up, compare planned, allocated, accepted, and advertised prefixes. Use [BGP route visibility](https://docs.aws.amazon.com/directconnect/latest/UserGuide/bgp-route-visibility.html) to inspect the routes, and alarm on [`VirtualInterfaceBgpPrefixesAccepted`](../observability/service-monitoring.md) as usage approaches the VIF allocation |

The default VIF allocation can be smaller than a fragmented route set, and advertising more prefixes than the allocation takes the BGP session down. Increasing it is bounded by the per-VIF ceiling and does not raise downstream route-table limits. Summarize first, then allocate capacity for the routes that remain.

#### Plan IPv6 from the start

Every VIF type supports IPv6 BGP sessions. Configure IPv6 alongside IPv4 on each VIF from the beginning, even if your on-premises hosts are IPv4-only today. The AWS side supports dual-stack; the hard part is the on-premises rollout, and having the AWS side ready means you can adopt IPv6 when the on-premises network is ready without reopening VIF configuration.

### When to use AWS Direct Connect

Choose the path from the workload requirement:

| Requirement | Recommended path | Why |
| --- | --- | --- |
| Predictable bandwidth or latency beyond what the public internet provides | **Direct Connect** | A dedicated private path delivers more consistent network performance |
| Sustained data transfer out of AWS | **Direct Connect** | Lower egress pricing can offset the connection and provider costs |
| Compliance requires traffic to avoid the public internet | **Direct Connect** | Traffic stays on the private connectivity path |
| Connectivity must be available in days | **Site-to-Site VPN**, or **AWS Interconnect - last mile** where your sites already connect to a supported provider in your metro | Direct Connect requires provider coordination and physical provisioning; Interconnect - last mile uses capacity AWS and the provider have already provisioned |
| Traffic is low-volume or short-lived | **Site-to-Site VPN** | A dedicated connection adds cost and provisioning work that the workload does not justify |

For production resilience, use independent Direct Connect connections across locations, adding provider diversity where one carrier could affect both paths. Site-to-Site VPN can provide fast-start connectivity or an encryption overlay, but it does not replace resilient Direct Connect connections.

### Combining AWS Direct Connect with other Hybrid Networking services

| Combination | AWS Direct Connect handles | Other service handles |
| --- | --- | --- |
| **Direct Connect + Site-to-Site VPN** | Private path into AWS | IPsec overlay on top of Direct Connect when MACsec is not available (for example, sub-10 Gbps hosted connections or compliance baselines that require layer-3 encryption) |
| **Direct Connect + SD-WAN (via TGW/Cloud WAN Connect)** | Underlying transport between on-premises SD-WAN appliances and AWS | Overlay delivered by the SD-WAN solution |
| **Direct Connect + AWS Interconnect - last mile** | Private path for sites and metros that Interconnect - last mile does not cover | Managed private path for sites served by a supported network provider; both can attach to the same Direct Connect gateway |
| **Direct Connect + AWS Interconnect - multicloud** | On-premises hybrid path | Cloud-to-cloud path between AWS and another provider; the two can share a Direct Connect gateway |
| **Direct Connect + Route 53 Global Resolver (via Cloud WAN)** | Private path for on-premises DNS queries into AWS Cloud WAN | Anycast, multi-Region DNS resolution with DNS filtering for on-premises clients, without per-Region inbound endpoints. If the resolver does not run in the Region of a Direct Connect interface, queries are spread across all the resolver's Regions on the same continent instead of the closest one, so run the resolver in the Regions where your Direct Connect interfaces terminate. See [DNS Architecture](../foundation/dns.md#global-resolver-for-clients-outside-vpcs) |
| **Direct Connect + Route 53 private endpoint health checks** | Private path from a health check source VPC to on-premises targets | Health detection and DNS failover for private hosted zone records between AWS and on-premises endpoints. The check measures reach from the source, so a Direct Connect failure marks the on-premises target unhealthy and fails over clients that could still reach it. See [DNS Architecture](../foundation/dns.md#use-private-endpoint-health-checks-for-dns-failover-of-private-and-hybrid-endpoints) |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS Direct Connect documentation**

    ---

    Complete service documentation covering connections, virtual interfaces, Direct Connect gateway, SiteLink, and MACsec.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)

*   :material-file-document: **AWS Interconnect - last mile documentation**

    ---

    Managed on-premises connectivity through a supported network provider: prerequisites, attach point, and network planning choices.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/interconnect/latest/userguide/getting-started-lastmile.html)

*   :material-file-document-outline: **Resiliency Toolkit**

    ---

    AWS's recommended resiliency models (development, high, maximum) and the guided workflow for implementing them.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resilency_toolkit.html)

*   :material-post: **AWS Direct Connect blog posts**

    ---

    Architecture walkthroughs, feature announcements, and implementation guides from the AWS Networking and Content Delivery blog.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-direct-connect/)

*   :material-currency-usd: **AWS Direct Connect pricing**

    ---

    Pay-as-you-go port-hour charges for dedicated and hosted connections plus data transfer out pricing that is typically lower than internet egress, and the flat-rate model for dedicated connections.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/directconnect/pricing/)

*   :material-currency-usd: **AWS Interconnect - last mile pricing**

    ---

    Hourly charges set by provisioned bandwidth and a pricing tier based on the metro and the farthest attached AWS Region, with no per-GB data transfer. The provider bills its service separately.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/interconnect/lastmile/pricing/)

</div>

## Encrypted on-premises connectivity with AWS Site-to-Site VPN

[AWS Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html) provides encrypted IPsec connectivity between your on-premises networks and AWS over the public internet. Each VPN connection consists of two IPsec tunnels terminating on separate AWS endpoints for redundancy, and supports both static routing and dynamic routing with BGP. Site-to-Site VPN can terminate on a virtual private gateway attached to a VPC, on a Transit Gateway, or on an AWS Cloud WAN core network.

Site-to-Site VPN is the fastest way to establish hybrid connectivity. It is commonly used as the primary path for sites that do not require a private circuit, for short-lived connectivity such as data migrations, and as an IPsec overlay on top of Direct Connect when MACsec is not available and layer-3 encryption is required.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-shield-key: **IPsec encryption with two tunnels per connection**

    ---

    Every VPN connection provides two IPsec tunnels terminating on endpoints in separate Availability Zones.

*   :material-speedometer: **Standard and Large tunnel bandwidth**

    ---

    Large tunnels provide higher per-tunnel throughput than standard tunnels, removing the need for complex ECMP bonding on high-throughput workloads. See [Site-to-Site VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html) for current per-tunnel values. Large tunnels are available on Transit Gateway VPN and AWS Cloud WAN VPN attachments.

*   :material-office-building-marker: **VPN Concentrator for many remote sites**

    ---

    A Transit Gateway attachment that aggregates many low-bandwidth VPN connections into a single attachment. Size it on sites per Concentrator, bandwidth per site and aggregate bandwidth per Concentrator; see [VPN Concentrator attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpn-concentrator-attachments.html) and [Site-to-Site VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html) for current values. Designed for distributed enterprises with dozens of branches (retail, hospitality, healthcare) that previously required managing multiple virtual concentrator appliances in AWS.

*   :material-rocket-launch: **Accelerated VPN**

    ---

    Routes VPN traffic through AWS Global Accelerator and the AWS edge network, reducing jitter and improving throughput for customers far from the AWS Region. Available on Transit Gateway VPN connections.

*   :material-router: **Private IP VPN over Direct Connect**

    ---

    Terminates the VPN on a private IP address reachable over a Direct Connect connection instead of the public internet. Useful when you want IPsec encryption on top of a Direct Connect circuit without exposing the tunnel endpoint to the internet.

*   :material-network: **Dynamic routing with BGP**

    ---

    BGP on each tunnel lets the on-premises router learn AWS prefixes dynamically and advertise on-premises prefixes into AWS. Static routing is supported for devices that don't run BGP, but BGP is strongly recommended for any non-trivial topology.

*   :material-ip-network: **Dual-stack support**

    ---

    VPN connections carry IPv4 or IPv6 traffic inside the tunnels. Dual-stack requires a separate VPN connection for each protocol.

</div>

### AWS Site-to-Site VPN Best Practices

#### Use multiple VPN connections with diverse ISP paths and dynamic routing

Every VPN connection provides two IPsec tunnels, but both terminate on AWS endpoints within the same connection. For production resiliency, provision **two or more VPN connections**, terminate them on different on-premises routers, and have each router reach AWS over a **different ISP** so a single-provider outage does not take down both paths at once. Use BGP on every tunnel so AWS learns and fails over between paths automatically, reports reachability through session state, and lets you steer traffic with BGP attributes; static routing skips all of that and is almost never appropriate for production. If an on-premises device does not support BGP, the fix is to replace the device rather than build around it.

#### Terminate VPN on Transit Gateway or AWS Cloud WAN, not virtual private gateways

A VPN to a virtual private gateway reaches exactly one VPC. A VPN to a Transit Gateway or AWS Cloud WAN core network reaches every VPC the hub routes to, with segmentation applied through route tables or network policy. For any environment with more than one VPC, terminate VPN on a Transit Gateway or AWS Cloud WAN.

This also enables Large tunnels, which carry more throughput per tunnel than standard tunnels, and ECMP across multiple VPN attachments, neither of which is available on virtual private gateway VPN. Accelerated VPN additionally requires a Transit Gateway. See [Site-to-Site VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html) for current per-tunnel values.

#### Use Site-to-Site VPN as a degraded-capacity backup for Direct Connect, not as resiliency

A single high-capacity Direct Connect connection with Site-to-Site VPN as the only failover is a common design, and it fails in a predictable way: the surviving VPN path carries a fraction of the primary's capacity, and the outage that triggers it is often the loss of the single Direct Connect location. Treat the VPN as a path that keeps the business running at reduced capacity. It isn't Direct Connect-level resiliency. For critical workloads, add Direct Connect connections in a second location first, as described in [Design resiliency across locations and devices](#design-resiliency-across-locations-and-devices), and keep the VPN as a further fallback. Terminate the VPN on a different customer router and internet connection from the Direct Connect path, so that one device or carrier failure doesn't take down both. A VPN backup fits workloads that tolerate reduced capacity.

When you use VPN as the backup, these decisions determine whether it works during a failure:

* **Terminate the backup on Transit Gateway or AWS Cloud WAN with BGP.** Dynamic routing gives automatic failover and ECMP across connections. Static routing gives neither. A virtual private gateway supports neither Large tunnels nor ECMP (see [Terminate VPN on Transit Gateway or AWS Cloud WAN, not virtual private gateways](#terminate-vpn-on-transit-gateway-or-aws-cloud-wan-not-virtual-private-gateways)).
* **Size the backup against the failure state.** The constraining dimension is per-tunnel throughput, which differs between the standard tunnel and the Large Bandwidth Tunnel (see the [tunnel options](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html) and the [VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)). The AWS documentation lists Direct Connect backup for high-capacity circuits as a design use case for Large tunnels. With ECMP, traffic uses both tunnels of each connection, and you add VPN connections to go beyond that. Size for one tunnel down, because tunnel maintenance takes tunnels down one at a time and the backup may be carrying traffic when it happens. [Size capacity for the failure state](#size-capacity-for-the-failure-state) applies to the backup as well: decide what share of peak traffic the backup must carry and which workloads you shed or throttle when it can't.
* **Choose Large tunnels when capacity matters.** Set the tunnel bandwidth when you create the connection where you can. In supported Regions you can also change it on an existing connection ([Modify VPN connection options](https://docs.aws.amazon.com/vpn/latest/s2svpn/modify-vpn-connection-options.html)). Elsewhere you recreate the connection, which resets its tunnels.
* **Know the Large tunnel constraints.** Both tunnels of a connection must use the same bandwidth option. Accelerated VPN isn't supported with Large tunnels. The customer gateway needs a fixed IP address. Large tunnels aren't available on a virtual private gateway or in every Region, so check availability before you design around them.
* **Advertise the same prefixes over both paths.** The most specific route wins first, and only for the same prefix length does the hub's [route evaluation order](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html#tgw-route-evaluation-overview) apply. On a transit gateway, routes propagated from a Direct Connect gateway are preferred over routes propagated from a VPN, so the VPN acts as the backup only when both paths advertise the same prefix length. A VPN that advertises a more specific prefix than Direct Connect pulls traffic onto the VPN while Direct Connect is healthy. On AWS Cloud WAN, local preference, AS path length, and MED are [compared before the attachment type](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-route-evaluation.html), so also keep the VPN advertisements less preferred, for example by prepending the AS path on the VPN BGP sessions, and confirm the result in the core network's route table. Apply the same rule to traffic from on premises by setting preference on your routers. Dual-stack designs need the same symmetry for IPv6 prefixes.
* **Plan for the MTU drop on failover.** If workloads use jumbo frames over Direct Connect, traffic that fails over to VPN must fit a 1500-byte MTU with IPsec overhead, on standard and Large tunnels alike. Clamp TCP MSS on the customer gateway and make sure ICMP for path MTU discovery isn't blocked, or large packets are dropped after failover.
* **Test failover with real load.** Run the failure with the surviving path carrying production-level traffic and check that BGP converges, that routes return, and that applications meet their recovery requirements. A backup that has never carried real load is an assumption.

VPN as the backup also has a cost dimension. A VPN connection bills per connection-hour, and Large tunnels are priced separately from standard tunnels, so a backup sized to carry a large share of peak traffic costs more while it sits idle (see [Site-to-Site VPN pricing](https://aws.amazon.com/vpn/pricing/)). While it carries traffic, data transfer out of AWS is charged at internet rates instead of [Direct Connect](https://aws.amazon.com/directconnect/pricing/) rates. Compare the total with a second Direct Connect connection, including its port hours and the provider circuit, before you decide.

***Key insight:*** *VPN backup for Direct Connect keeps traffic flowing at reduced capacity. Size it against the failure state, use Large tunnels on a transit gateway or core network when capacity matters, and add a second Direct Connect location for traffic that can't tolerate the reduction.*

#### Match the VPN option to the site profile

Standard Site-to-Site VPN connections fit most sites. Two profiles call for a different option:

* **Many low-bandwidth sites**: [VPN Concentrator](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpn-concentrator-attachments.html) aggregates many sites into one Transit Gateway attachment. Without it, each site needs its own connection and attachment, and both are [charged per hour](https://aws.amazon.com/vpn/pricing/). It runs BGP-only routing on AZ-redundant endpoints, so routing policies and security rules apply consistently across all sites. Size it on sites per Concentrator and bandwidth per site ([current values](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpn-concentrator-attachments.html)): a site that needs more than the per-site bandwidth belongs on a standard connection, and a footprint larger than one Concentrator takes needs more than one Concentrator. Consider it from around 25 sites that fit this profile, such as retail chains, hotels, healthcare branches or field offices. For a handful of sites, use standard connections.
* **Distant sites**: [Accelerated VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/accelerated-vpn.html) routes traffic through the AWS Global Accelerator edge network instead of the public internet, reducing jitter and improving throughput. It matters most when the site is on a different continent from the Region or internet routing between them is unreliable. Acceleration is available only on connections attached to a Transit Gateway and can't be turned on or off after creation, so decide when you create the connection. It can't be used with a Direct Connect public virtual interface, and with certificate-based authentication the customer gateway must support IKE fragmentation.

#### Plan IPv6 from the start

A Site-to-Site VPN connection carries either IPv4 or IPv6 traffic inside its tunnels, not both, so dual-stack needs a separate connection for each protocol. Account for that in connection and attachment planning. You can't enable IPv6 on an existing connection, only replace it, and virtual private gateways don't carry IPv6 traffic, so decide before you create the connection.

#### Add a post-quantum key exchange to IKEv2 tunnels

Traffic recorded today can be decrypted later if quantum computers break the Diffie-Hellman exchange that derives the tunnel keys. Where data must stay confidential for years, or policy requires post-quantum cryptography, add an [additional key exchange round](https://docs.aws.amazon.com/vpn/latest/s2svpn/tunnel-configure.html) (RFC 9370) in both phase 1 and phase 2 that permits only ML-KEM methods: 35 (ML-KEM-512), 36 (ML-KEM-768) or 37 (ML-KEM-1024). The tunnel keys then derive from both exchanges, so the classical Diffie-Hellman exchange stays in place. A round that also permits classical groups can negotiate one of them and add no post-quantum protection. It costs nothing extra and needs IKEv2, so make it the default for new connections whose customer gateway supports it. Rounds are configured per connection, so on dual-stack add them to the IPv6 connection as well. On a VPN over Direct Connect, this is how the IPsec overlay can meet a post-quantum encryption baseline.

A new round defaults to `required`, and a required round stops the tunnel from establishing if the customer gateway can't negotiate it. Keep it `required` on new connections whose customer gateway supports ML-KEM. To add a round to an existing tunnel, set it to `optional` first: with it, a device that can't negotiate ML-KEM brings the tunnel up on Diffie-Hellman alone, with no error. Confirm with `GetActiveVpnTunnelStatus` that both tunnels negotiated the round, then switch to `required`. Each change interrupts the tunnel for up to several minutes, so modify one tunnel at a time while traffic runs on the other.

#### Monitor tunnel state, BGP sessions, and enable Site-to-Site VPN logs

CloudWatch publishes `TunnelState`, `TunnelIpAddress`, and BGP session state metrics per tunnel. Alarm on tunnel state transitions and on BGP session flap counts. A single tunnel going down is expected to happen periodically (AWS performs planned maintenance on tunnel endpoints); both tunnels down on the same connection for more than a few minutes is an outage.

Enable [Site-to-Site VPN logs](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-logs.html) on every connection. These logs capture IKE negotiations, IPsec tunnel establishment, dead peer detection, and BGP routing activity, which is the information you need to troubleshoot a failed negotiation or a flapping session. Without them, diagnosing a tunnel that won't establish typically means pulling logs from the on-premises device alone; with them, both sides of the conversation are visible in one place.

### When to use AWS Site-to-Site VPN

Site-to-Site VPN fits any of the following:

* You need hybrid connectivity running today and Direct Connect takes longer to provision.
* The site is small or remote, and the cost and physical provisioning of a Direct Connect circuit aren't justified.
* You need an encrypted overlay on top of Direct Connect because MACsec is not available (sub-10 Gbps hosted connections) or compliance requires layer-3 encryption.
* Connectivity is short-lived, for example, a one-time data migration where internet-based encrypted throughput is sufficient.
* You're connecting many small branch offices that collectively would need more Direct Connect circuits than is practical (VPN Concentrator is typically the right tool at scale).

Site-to-Site VPN is **not** the right choice when you need predictable latency beyond what the public internet can guarantee, when you transfer volumes of data where internet egress cost becomes prohibitive, or when compliance specifically requires private physical circuits rather than encrypted overlays.

### Combining AWS Site-to-Site VPN with other Hybrid Networking services

| Combination | Site-to-Site VPN handles | Other service handles |
| --- | --- | --- |
| **VPN + AWS Direct Connect** | IPsec overlay on top of Direct Connect when MACsec is not available or layer-3 encryption is required, including post-quantum key exchange (see [Add a post-quantum key exchange to IKEv2 tunnels](#add-a-post-quantum-key-exchange-to-ikev2-tunnels)) | Private path into AWS |
| **VPN + Route 53 private endpoint health checks** | Encrypted path from a health check source VPC to on-premises targets | Health detection and DNS failover for private hosted zone records between AWS and on-premises endpoints. The check runs over the VPN, so losing the VPN path marks the target unhealthy even when it is up. Run both tunnels with dynamic routing, so that a single tunnel failure doesn't fail the check. See [DNS Architecture](../foundation/dns.md#treat-the-network-path-from-the-source-as-part-of-the-check) for the access rules |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS Site-to-Site VPN documentation**

    ---

    Complete service documentation covering tunnel configuration, BGP, Transit Gateway and AWS Cloud WAN attachments, Large tunnels, and Accelerated VPN.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)

*   :material-file-document-outline: **Accelerated VPN**

    ---

    How to enable Accelerated VPN and when it improves throughput for distant sites.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpn/latest/s2svpn/accelerated-vpn.html)

*   :material-file-document-multiple-outline: **Hybrid Connectivity whitepaper**

    ---

    AWS whitepaper covering Site-to-Site VPN, Direct Connect, and SD-WAN architectures for hybrid connectivity.

    [:octicons-arrow-right-24: Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/hybrid-connectivity/hybrid-connectivity.html)

*   :material-post: **AWS Site-to-Site VPN blog posts**

    ---

    Architecture patterns, feature announcements, and implementation guides from the AWS Networking and Content Delivery blog.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-vpn/aws-site-to-site-vpn/)

*   :material-currency-usd: **AWS Site-to-Site VPN pricing**

    ---

    Per-connection-hour charges plus data transfer, with separate pricing for standard and Large tunnels and for Accelerated VPN.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/vpn/pricing/)

</div>

## SD-WAN integration with AWS Transit Gateway and AWS Cloud WAN

This section is for organizations that already run SD-WAN across their branches and data centers and want AWS to participate in that overlay as a first-class site. The SD-WAN vendor handles the overlay itself (path selection, WAN optimization, site-to-site encryption, orchestration); AWS provides the attach point that brings the overlay into the AWS network plane.

The integration mechanism is **Connect attachments** on [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-connect.html) or [AWS Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-connect-attachment.html). A Connect attachment carries multiple Connect peers, each with BGP for dynamic routing between the SD-WAN appliance and AWS. BGP is the standard control plane every SD-WAN vendor speaks. The tunnel protocol, the underlay, and the supported landing service differ between Transit Gateway and AWS Cloud WAN, and those differences shape the integration design; the sections that follow cover them.

![SD-WAN integration showing on-premises devices connecting through virtual SD-WAN appliances in a Transit VPC to Transit Gateway or Cloud WAN, which routes to workload VPCs](../assets/connectivity/sdwan-integration.png)
/// caption
SD-WAN integration — [Drawio Source](../assets/connectivity/sdwan-integration.drawio)
///

**Integration building blocks**:

<div class="grid cards" markdown>

*   :material-hub: **Transit Gateway vs AWS Cloud WAN differences**

    ---

    Both services support Connect attachments with BGP, but the supported **tunnel protocol** and **underlay** differ. Transit Gateway Connect uses GRE only and supports both VPC and Direct Connect underlays. AWS Cloud WAN Connect supports GRE and **Tunnel-less Connect** (a higher-performance option that eliminates encapsulation overhead), and the underlay must be a VPC attachment; Direct Connect gateway is not supported. Pick the landing service that matches your existing AWS network backbone.

*   :material-tunnel: **GRE and Tunnel-less Connect**

    ---

    GRE encapsulates the BGP and data traffic in a tunnel between the SD-WAN appliance and the AWS side. Tunnel-less Connect (AWS Cloud WAN only) skips the encapsulation entirely, so BGP runs directly between the appliance and Cloud WAN. Tunnel-less removes GRE overhead and typically delivers higher per-peer throughput.

*   :material-router-wireless: **VPC or Direct Connect underlay (Transit Gateway only)**

    ---

    For Transit Gateway Connect, the underlay can be a VPC (where SD-WAN virtual appliances run as EC2 instances) or a Direct Connect attachment (where the SD-WAN appliance is on-premises and peers with AWS over Direct Connect via a Direct Connect gateway). The right choice depends on where you want your SD-WAN appliances to sit. AWS Cloud WAN Connect currently supports VPC underlay only.

*   :material-chart-pie: **Segment SD-WAN traffic into AWS environments**

    ---

    With Transit Gateway route tables or AWS Cloud WAN segments, you can map SD-WAN traffic classes (production, non-production, guest, IoT) to distinct routing domains inside AWS. This requires either multiple Connect peers (one per segment) or SD-WAN-side encapsulation that the vendor then maps to the appropriate AWS segment.

*   :material-ip-network: **Dual-stack support**

    ---

    Connect attachments support IPv4 and IPv6 BGP sessions on the same GRE tunnel, so you can propagate IPv4 and IPv6 routes between the SD-WAN overlay and the AWS network without provisioning separate tunnels.

</div>

### Best Practices for integrating SD-WAN networks with AWS

#### Choose the underlay based on where the SD-WAN appliance lives

If the SD-WAN vendor recommends running virtual appliances inside AWS (a common pattern), use a VPC-based Connect attachment on either Transit Gateway or AWS Cloud WAN: deploy the appliances in a transit VPC, attach the VPC to the chosen service, then layer the Connect attachment on top. The SD-WAN overlay connects on-premises devices to the appliances over the internet or Direct Connect.

If the SD-WAN appliances stay on-premises and peer with AWS directly, use a Transit Gateway Connect attachment with a Direct Connect underlay (via a Direct Connect gateway). The on-premises SD-WAN devices establish GRE peers to the Transit Gateway over the Direct Connect circuit. This removes the virtual-appliance tier in AWS entirely, at the cost of requiring Direct Connect everywhere the SD-WAN terminates. This pattern is currently Transit Gateway only; AWS Cloud WAN Connect does not support a Direct Connect gateway underlay.

#### Design for Connect peer redundancy per segment

A Connect attachment supports up to four Connect peers, each with two BGP sessions. For redundancy, provision at least two Connect peers per attachment, terminated on different SD-WAN appliances or different on-premises devices. AWS strongly recommends configuring both BGP sessions on every Connect peer; running a single session removes protection against BGP control plane failures during AWS maintenance events.

If you're segmenting SD-WAN traffic into multiple AWS environments (for example, production and non-production over the same Connect attachment), each segment typically requires its own Connect peer with routes filtered appropriately.

#### Use AWS Cloud WAN segments instead of Transit Gateway route tables for multi-Region SD-WAN

For a single-Region SD-WAN landing, Transit Gateway Connect with route table segmentation works well. For global SD-WAN deployments that land in multiple AWS Regions, AWS Cloud WAN Connect attachments into policy-defined segments are operationally simpler: the segmentation is part of the network policy, applied consistently across Regions, rather than being managed per-Region through individual Transit Gateway route tables.

Existing Transit Gateway Connect deployments can migrate incrementally. AWS Cloud WAN peers with Transit Gateways, so the SD-WAN attachments can stay on Transit Gateway while other traffic moves to AWS Cloud WAN.

#### Keep BGP prefix counts manageable

Connect peers support larger prefix counts than IPsec VPN (multi-protocol BGP with many thousands of prefixes is viable), but SD-WAN overlays often advertise every branch subnet as a separate prefix and the numbers grow quickly. Summarize on the SD-WAN side where possible, and monitor received-route counts on the AWS side through CloudWatch. Approaching per-peer limits is easy to miss until an advertisement storm triggers them.

If you land SD-WAN on AWS Cloud WAN, you can also summarize on the AWS side through [routing policies](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html): aggregate the prefixes announced to the Connect attachment, or filter routes arriving/leaving the AWS Cloud WAN network. This is useful when the SD-WAN orchestrator can't summarize cleanly at the source, or when different segments need different views of the branch prefix space.

#### Plan IPv6 from the start

Configure IPv6 BGP sessions alongside IPv4 on every Connect peer from the beginning. SD-WAN vendors are increasingly IPv6-capable, and the AWS side supports dual-stack natively. Retrofitting IPv6 after the fact often requires coordination with the SD-WAN orchestrator, which is smoother when the Connect peers are already dual-stack.

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **Transit Gateway Connect documentation**

    ---

    Complete documentation on Connect attachments, Connect peers, GRE and BGP configuration, and VPC or Direct Connect underlays.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-connect.html)

*   :material-file-document-outline: **AWS Cloud WAN Connect attachments**

    ---

    How to use Connect attachments with AWS Cloud WAN and policy-driven segments for global SD-WAN deployments.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-connect-attachment.html)

</div>

## Multi-cloud connectivity

Cross-cloud data movement is a design cost to minimize before choosing or sizing connectivity; no link fixes application tiers or datasets placed where every interaction crosses the cloud boundary. In a multi-cloud workload — a database in one cloud, an analytics platform in another, and an application in AWS consuming both — placement determines how much traffic the network must carry and whether the workload can meet its latency, resilience, and cost requirements.

Before choosing connectivity, look for traffic that placement can remove:

| Workload signal | Design response | Why |
| --- | --- | --- |
| **Chatty application and database tiers** | Keep them in the same cloud and, where possible, the same Region | A higher-capacity link cannot remove repeated round-trip latency |
| **Compute repeatedly reads the same remote data** | Move compute to the data, or stage and cache the data near the compute | Re-reading the dataset wastes bandwidth and leaves compute waiting |
| **Only part of a dataset is consumed** | Build an inventory-driven selection list at the transfer service, then copy only the required objects or partitions; replicate everything only when the workload needs a complete, current copy | Unused data still consumes transfer and storage |
| **One-time bulk movement drives capacity** | Use temporary AWS Interconnect capacity or a time-bound bulk-transfer service with its own completion target | Interconnect can scale back down; a slow-to-resize partner cross-connect should not remain sized for a temporary peak |

Keep management, migration, and recovery orchestration reachable independently of the cross-cloud data path; if the link fails and the tooling depends on it, the tooling needed to diagnose the failure or restart the transfer fails with it. After reducing avoidable movement, measure the remaining steady-state traffic and size connectivity from its throughput, latency, and completion-time requirements. Compare Transit Gateway or Cloud WAN data processing, peer-cloud transfer charges, inter-Region legs in either cloud, replicated storage, idle compute, and hourly link capacity. AWS Interconnect has no per-GB data transfer charge of its own, but AWS hub processing, peer-cloud, and inter-Region charges remain. The same placement decisions apply to IPv4 and IPv6.

### AWS Interconnect

Connecting AWS VPCs to another cloud's networks historically required building the path yourself: provisioning Direct Connect to a colocation facility, cross-connecting to the other cloud's equivalent service, and maintaining the physical and BGP configuration on both sides. [AWS Interconnect](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html) changes that by offering a managed, direct cloud-to-cloud connection that AWS and the peer cloud provision and maintain end to end.

AWS Interconnect is the default wherever a supported Region pair exists. Where one doesn't, extend a supported pair from inside each cloud before reaching for a partner-based cross-connect or an internet VPN — a coverage gap is usually a routing problem, not a reason to build the path yourself.

AWS Interconnect is a fully managed service that creates a private, high-speed connection between AWS VPCs and another cloud provider's networks. AWS Interconnect - multicloud is Region-paired: each Interconnect ties one AWS Region to one Region in the peer cloud, and you provision an Interconnect per pair you need to reach. The set of supported cloud providers and Region pairs is expanding — check [Regional availability](https://docs.aws.amazon.com/interconnect/latest/userguide/region-availability.html) for the current list before designing around a specific pair. On the AWS side, an Interconnect attaches to a Direct Connect gateway, which in turn associates with a Transit Gateway, AWS Cloud WAN core network, or virtual private gateway.

Unlike the do-it-yourself alternative at a colocation, AWS Interconnect abstracts away physical cross-connects, BGP configuration, and VLAN provisioning. You select the AWS Region, the peer cloud's Region, the required bandwidth, and the provider, and AWS and the provider provision both sides automatically. Capacity can be scaled up or down without re-provisioning.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-cloud-sync: **Direct AWS ↔ other-cloud connectivity**

    ---

    A single managed object (the *interconnect*) connects a Direct Connect gateway to the peer cloud's attach point. Traffic rides the AWS global backbone to the provider and hands off directly, with no intermediate internet hops.

*   :material-shield-lock-outline: **Fully managed MACsec encryption**

    ---

    Every physical link is encrypted with IEEE 802.1AE MACsec between the AWS router and the provider's router, and AWS and the provider own the key lifecycle — there is no CKN/CAK pair for you to generate, rotate, or associate, and no bandwidth tier that lacks the capability. Traffic only flows when the encryption session is active, so no unencrypted path exists.

*   :material-check-all: **Built-in maximum resiliency**

    ---

    Every Interconnect is provisioned across redundant devices in at least two physically distinct facilities with independent power and networking. Multicloud connections use a four-connection model with ECMP load balancing, so at least one link stays up during planned maintenance or a device failure. A single Interconnect carries a **99.99% monthly uptime [SLA](https://aws.amazon.com/interconnect/sla/)**.

*   :material-speedometer: **Elastic bandwidth**

    ---

    Capacity can be increased or decreased without re-provisioning cross-connects or coordinating with the provider.

*   :material-router-network: **Direct Connect gateway as the AWS attach point**

    ---

    The AWS side of the Interconnect attaches to a Direct Connect gateway, which then associates with a Transit Gateway, AWS Cloud WAN core network, or virtual private gateway.

*   :material-clock-fast: **Fast provisioning**

    ---

    Interconnects are typically provisioned within minutes using the create-and-accept workflow between AWS and the provider. No cross-connect ticket, no BGP configuration, no VLAN negotiation.

</div>

### AWS Interconnect Best Practices

#### Use AWS Interconnect as the default for supported Region pairs and providers

Where AWS Interconnect supports the AWS Region and peer cloud Region you need, it should be the default choice. The operational difference versus the partner-based Direct Connect alternative is substantial: no cross-connect, no BGP on your routers, no provider coordination during capacity changes, and MACsec on every link with no keys for you to manage.

The reason to look elsewhere is coverage, so check [Regional availability](https://docs.aws.amazon.com/interconnect/latest/userguide/region-availability.html) rather than assuming a pair is listed. If it isn't, ask whether a supported pair can reach your Regions from inside each cloud (see [No supported pair for the Regions you need](#no-supported-pair-for-the-regions-you-need)) before abandoning AWS Interconnect. The partner-based approach and internet-based VPN are for clouds that aren't supported at all, or where the backbone path works but an existing colocation or carrier footprint makes one more cross-connect more efficient than inter-Region data transfer on two backbones.

#### Treat a single Interconnect as the resilient unit

The 99.99% [SLA](https://aws.amazon.com/interconnect/sla/) applies to one Interconnect because the redundancy is inside the object — a four-connection ECMP fabric across at least two facilities, pre-provisioned by AWS and the provider. Direct Connect reaches the same commitment only through a Multi-Site Redundant Deployment you need to manage; a single Direct Connect connection sits on a 95% tier. The mistake is importing that Resiliency Toolkit habit and provisioning a second Interconnect on the same Region pair for redundancy. That doubles cost without raising the commitment, because both ride the same fabric. Add Interconnects only for a different Region pair.

What stays yours is everything behind the demarcation point: the Direct Connect gateway association, the Transit Gateway or Core Network Edge, and the workload. SLA eligibility requires the endpoint to span two or more Availability Zones, so a single-AZ target is both an availability risk and outside the commitment.

***Key insight:*** *AWS Interconnect turns resiliency from something you architect into something you inherit. The design question moves from "how many circuits and locations" to "is everything behind the Direct Connect gateway as available as the Interconnect in front of it."*

#### Use AWS Cloud WAN to decouple AWS-Region from Interconnect-Region

A virtual private gateway or Transit Gateway can only reach an Interconnect in its own AWS Region, even through a Direct Connect gateway. Attach that Direct Connect gateway to **AWS Cloud WAN** instead and the constraint disappears: any Core Network Edge can reach any Interconnect, so one Interconnect serves workloads in every Region in the core network.

The regional constraint is enforced, not advisory: attaching an Interconnect to a Direct Connect gateway that is already associated to a Transit Gateway in a remote Region fails outright.

The peer cloud's side is a different story: the peer cloud Region an Interconnect pairs with is fixed by the Interconnect itself, and AWS Cloud WAN does nothing to change that. Landing traffic in a different peer cloud Region means either an Interconnect paired with that Region, or a hop from the paired Region using whatever cross-Region connectivity that cloud offers — which is for you to verify on their side, not something AWS Cloud WAN can do for you. See [No supported pair for the Regions you need](#no-supported-pair-for-the-regions-you-need) for when that hop is the right answer.

#### Watch the pricing tier as the Interconnect's reach grows

AWS Interconnect has no per-GB data transfer charge. You pay an hourly rate set by two inputs: the bandwidth you provision, and a [pricing tier](https://docs.aws.amazon.com/interconnect/latest/userguide/interconnect-pricing.html) from 1 (local) to 5 (maximum scope) reflecting the geographic distance between the Interconnect's local Region and the Regions whose traffic uses it. The Interconnect is subscribed to the lowest tier covering every path in use, so the farthest Region sets the price for all of them. A locally associated Transit Gateway or virtual private gateway is always Tier 1, since the association can only be in the Interconnect's local Region. For AWS Cloud WAN, the routing benefit carries a cost consequence. Adding a Core Network Edge re-evaluates the tier, so a new AWS Region can move an Interconnect several tiers up.

For proof-of-concept work, AWS Interconnect - multicloud includes one free local (Tier 1) 500 Mbps interconnect per AWS Region per generally available cloud provider. This free tier covers the AWS side only — check the other provider's pricing.

#### Plan IPv6 from the start

AWS Interconnect supports both IPv4 and IPv6 BGP sessions to the Direct Connect gateway. Enable IPv6 alongside IPv4 on the Interconnect from the beginning so that when the peer cloud's IPv6 support catches up on your workloads' side, the transport is ready.

### When to use AWS Interconnect

AWS Interconnect is the right choice when:

* The AWS and peer cloud Regions you need are a supported pair, or reachable from one within each cloud.
* You want encrypted cloud-to-cloud traffic without running and maintaining IPsec tunnels.
* You want to avoid cross-connects at a colocation and BGP and VLAN coordination across two clouds and a facility.
* You expect bandwidth to change as workloads evolve, rather than committing to static capacity.

AWS Interconnect is **not** the right choice when:

* The cloud you need isn't supported at all — use [partner-based Direct Connect](#partner-based-aws-direct-connect-to-another-cloud) or [Site-to-Site VPN between clouds](#aws-site-to-site-vpn-between-clouds) instead.
* You already run a colocation footprint or carrier fabric reaching both clouds, and one more cross-connect costs less than inter-Region data transfer on both sides.
* The extra hop through a paired Region breaks your latency budget.

#### No supported pair for the Regions you need

An unsupported Region pair is not the same as an unsupported cloud. Land the Interconnect at a pair that *is* supported and carry each leg the rest of the way inside each cloud.

On the AWS side this is solved: a Direct Connect gateway attached to an AWS Cloud WAN core network lets any Core Network Edge reach any Interconnect on that gateway, so the Interconnect's Region doesn't have to be the Region your workload runs in. With Transit Gateway instead, inter-Region Transit Gateway peering gets you from the workload Region to the Region whose Interconnect is local. Both routes cost something: the AWS Cloud WAN route can raise the Interconnect's pricing tier, and the Transit Gateway peering route adds inter-Region data transfer charges.

On the peer cloud side, check that provider's documentation for how it carries traffic between its own Regions. The mechanisms, constraints, and charges differ by cloud, so confirm the target Region is reachable from the paired Region — and at what cost — before committing to this design.

| Consideration | Extend inside each cloud | Third-party interconnection provider |
| --- | --- | --- |
| Parties to manage | AWS and the peer cloud, one Interconnect object | You, the external connectivity provider, and both clouds |
| Cost shape | Hourly Interconnect charge at the tier the farthest Region sets, with no per-GB on the Interconnect itself, plus (optionally) each cloud's inter-Region data transfer | Provider port and fabric fees plus each cloud's private-connectivity charges |
| Latency | Predictable, but adds the hop through the paired Region | Can be shorter where the connectivity provider has presence near both target Regions |
| Encryption | MACsec on the Interconnect hop; each cross-Region leg stays on that cloud's own network | Yours to build, either MACsec in all ports or IPsec overlay |
| Provisioning | Minutes, through cloud consoles and APIs | Days to weeks, with cross-connects and BGP |

***Key insight:*** *A missing Region pair is a routing problem before it is a sourcing problem. Ask whether each cloud can carry the last leg internally before taking on a third party, cross-connects, and your own BGP.*

### Other multi-cloud options

These patterns apply where AWS Interconnect doesn't reach: clouds that aren't supported at all, or cases where the backbone path is technically viable but the economics or latency favor building the path yourself.

#### Partner-based AWS Direct Connect to another cloud

The long-established pattern: provision an AWS Direct Connect connection at a Direct Connect location that also houses a peer cloud's equivalent service (Google Cloud Partner Interconnect, Microsoft Azure ExpressRoute, Oracle FastConnect), order a cross-connect or use a virtual interconnection partner's fabric to bridge the two, and configure BGP on each side to advertise prefixes between the clouds.

This gives you private, high-bandwidth connectivity in Regions and cloud pairs that AWS Interconnect doesn't yet support, and it can be the right choice where you already have Direct Connect circuits and a colocation footprint and want to extend the same facility to connect a second cloud.

The trade-offs compared to AWS Interconnect:

* **Physical and logical cross-connect to manage**. Two clouds plus a facility means three parties.
* **BGP configuration on both sides**. The path isn't managed end to end; you configure BGP, maintain the sessions, and debug the combined behavior.
* **Encryption is your responsibility**. Cross-connects at colocation facilities aren't MACsec-encrypted by default. If compliance requires encryption, you run IPsec over the cross-connect, which reintroduces the tunnel overhead AWS Interconnect avoids.
* **Capacity changes take longer**. Scaling bandwidth usually means re-provisioning cross-connects rather than adjusting through a console.

This pattern is the right choice when AWS Interconnect doesn't cover the cloud or Region pair and the traffic volume or latency requirements don't tolerate the internet-based alternative.

#### AWS Site-to-Site VPN between clouds

The simplest multi-cloud option, and sometimes the only option for low-volume or short-lived workloads: establish Site-to-Site VPN from an AWS Transit Gateway or AWS Cloud WAN core network to the peer cloud's VPN gateway. BGP runs over the tunnels and carries prefixes between the clouds.

Internet-based VPN is fast to set up (no physical provisioning), cheap for low-volume workloads, and widely supported. It is also internet-based, which means performance is subject to public internet conditions, and it ties up IPsec throughput on both sides.

Use this when AWS Interconnect isn't available and the workload can tolerate internet-based performance, or for low-volume cloud-to-cloud traffic that doesn't justify a partner-based Direct Connect setup.

#### Comparing the multi-cloud options

| Aspect | AWS Interconnect | Partner-based Direct Connect | Site-to-Site VPN between clouds |
| --- | --- | --- | --- |
| Transport | AWS global backbone, direct handoff to peer cloud | Dedicated cross-connect at a colocation facility | Public internet |
| Management model | Fully managed by AWS and the provider | You manage BGP, VLANs, cross-connects across three parties | You manage BGP and IPsec on both sides |
| Encryption | MACsec by default | Your responsibility (typically IPsec overlay) | IPsec over internet |
| Provisioning time | Minutes | Days to weeks | Minutes |
| Capacity changes | Elastic, on demand | Requires cross-connect re-provisioning | Elastic on each cloud |
| Cost shape | Hourly per Interconnect by bandwidth and distance tier, no per-GB | Port hours, cross-connect fees, and data transfer out | Hourly per connection plus data transfer |
| SLA | [99.99%](https://aws.amazon.com/interconnect/sla/) per Interconnect | Depends on your deployment model: 99.99% multi-site redundant, 99.9% multi-site non-redundant, 95% single connection | [99.95%](https://aws.amazon.com/vpn/site-to-site-vpn-sla/) per VPN connection |
| Coverage today | Selected AWS Region pairs with supported clouds, expanding | All major clouds, subject to colocation footprint | All major clouds |
| Best for | Supported cloud pairs and Regions, production multi-cloud workloads | Cloud pairs and Regions not yet covered by AWS Interconnect, existing colocation deployments | Low-volume or short-lived workloads where the cloud pair or Region is not yet covered by AWS Interconnect |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS Interconnect documentation**

    ---

    Complete service documentation covering both the multicloud and last mile offerings, concepts, attach points, and supported Region pairs.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/interconnect/latest/userguide/what-is-interconnect.html)

*   :material-currency-usd: **AWS Interconnect pricing**

    ---

    Hourly charges set by provisioned bandwidth and a distance-based pricing tier, with no per-GB data transfer. Cross-connect fees are included in the managed service, unlike the partner-based alternative.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/interconnect/multicloud/pricing/)

</div>

## Connecting AWS partitions

An AWS partition, such as the AWS European Sovereign Cloud (`aws-eusc`), is separate from the commercial `aws` partition in its control plane, IAM, billing, and service endpoints. VPC peering, Transit Gateway peering, AWS PrivateLink, AWS RAM sharing, and Amazon S3 replication don't cross the boundary, so connecting a workload in one partition to another is a hybrid-style design, not a cross-Region one. For the partition model and the per-partition design decisions, see [AWS partitions and the AWS European Sovereign Cloud](../foundation/regions-azs.md#aws-partitions-and-the-aws-european-sovereign-cloud).

### Connect AWS partitions at the network or API layer

Provision AWS Direct Connect inside each partition. A Direct Connect connection or Direct Connect gateway in the commercial partition can't be extended into the sovereign partition, and the sovereign partition has its own Direct Connect points of presence. Terminate Direct Connect in a dedicated networking account in the sovereign partition, and share connectivity to workload VPCs through a Transit Gateway shared with AWS RAM. If your on-premises network already reaches the commercial partition, connect it to the sovereign partition with its own virtual interface or connection, or with Site-to-Site VPN. Don't try to bridge the two partitions through a shared Direct Connect gateway.

When a workload must reach the other partition, bridge only at the network or API layer, and do it deliberately. The documented options are TLS over the internet, Site-to-Site VPN over the internet, and Direct Connect to on-premises routers or to partner points of presence.

| Option | Choose it when | Trade-off |
| --- | --- | --- |
| **Application-layer TLS between public endpoints** | API traffic between workloads that can terminate TLS themselves. This is the simplest to operate | Each side exposes a public endpoint, and the application owns encryption. The path normally stays on the AWS backbone, but the sovereign partition can run without it and use its own internet providers, so don't depend on the path for privacy or latency |
| **Site-to-Site VPN between partitions** | The application can't terminate TLS itself, or you need an encrypted private overlay | AWS doesn't support a VPN between two AWS gateways, so one end is a third-party virtual appliance on Amazon EC2 that you operate. Per-tunnel throughput is a [VPN quota](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html), so use ECMP on Transit Gateway to aggregate more. It rides the same public path as the TLS option |
| **Direct Connect through on-premises or partner points of presence** | Traffic must stay private and predictable | Needs a connection in each partition and a routed path between them, with the connection and provider charges that come with it |

Use separate credentials per partition, because IAM credentials from one partition can't be used in another. Don't design a cross-partition role assumption, and don't treat the sovereign partition as one more Region in an existing Cloud WAN or Transit Gateway design. If you route between partitions over VPN or Direct Connect, allocate both partitions' IPv4 and IPv6 prefixes from one address plan, because each partition runs its own IPAM and neither sees the other's allocations. The [connectivity patterns between the AWS European Sovereign Cloud and the commercial partition](https://builder.aws.com/content/39IQ7P5k9lFISRIcglYzdSbSHJU/connectivity-patterns-between-aws-european-sovereign-cloud-and-aws-commercial-partition) post walks through each option, including a transit VPC with Transit Gateway Connect, with its bandwidth limits and charges.

***Key insight:*** *Partitions share no hubs, hybrid connections, or logging. Provision each in every partition, and join the partitions only at the network or API layer with separate credentials.*

### Documentation

<div class="grid cards" markdown>

*   :material-post: **Architecting a secure landing zone in the AWS European Sovereign Cloud**

    ---

    The partition boundary, what doesn't cross it, and how to terminate Direct Connect inside the sovereign partition.

    [:octicons-arrow-right-24: AWS Security Blog](https://aws.amazon.com/blogs/security/architecting-a-secure-landing-zone-in-the-aws-european-sovereign-cloud)

*   :material-post: **Sovereign failover design using the AWS European Sovereign Cloud**

    ---

    Cross-partition architectures and the three documented ways to connect partitions.

    [:octicons-arrow-right-24: AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/sovereign-failover-design-for-digital-sovereignty-using-the-aws-european-sovereign-cloud)

*   :material-file-document: **Overview of the AWS European Sovereign Cloud**

    ---

    Design approach and service scope of the sovereign partition.

    [:octicons-arrow-right-24: Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-european-sovereign-cloud/design-approach.html)

</div>

## Building your hybrid and multi-cloud stack

Real-world hybrid and multi-cloud architectures combine several of these services, with each one operating at the layer where it provides the most value.

The services covered in this page are complementary layers, not competing alternatives.

![Hybrid and multi-cloud stack showing three tiers: Client communication (Verified Access, Client VPN), Multi-cloud (AWS Interconnect - multicloud, Partner-based), and Hybrid connectivity (Direct Connect, AWS Interconnect - last mile, Site-to-Site VPN, SD-WAN)](../assets/connectivity/hybrid-stack.png)
/// caption
Hybrid and multi-cloud stack — [Drawio Source](../assets/connectivity/hybrid-stack.drawio)
///

### New environments

Organizations building hybrid and multi-cloud connectivity from scratch have the opportunity to adopt the patterns that scale best from day one:

1. **On-premises path and resiliency**: AWS Direct Connect terminating on a Transit Gateway or AWS Cloud WAN core network through a Direct Connect gateway, designed to the Resiliency Toolkit's maximum resiliency model (multiple connections across multiple locations and providers). Resiliency comes from multiple Direct Connect connections, not from pairing a single Direct Connect with a VPN fallback.
2. **Managed on-premises path where available**: AWS Interconnect - last mile for sites already connected to a supported network provider in a covered metro, which can attach to the same Direct Connect gateway as your Direct Connect connections.
3. **VPN where it adds value**: AWS Site-to-Site VPN on the same Transit Gateway or AWS Cloud WAN for fast-start sites that don't yet have Direct Connect, short-lived connectivity, or as an IPsec overlay on top of Direct Connect when MACsec is not available.
4. **Multi-cloud**: Minimize avoidable cross-cloud movement before sizing the link, then use AWS Interconnect - multicloud where supported. Use partner-based Direct Connect or Site-to-Site VPN between clouds only where AWS Interconnect coverage isn't there yet.
5. **SD-WAN integration**: Transit Gateway Connect or Cloud WAN Connect attachments if the organization already runs SD-WAN across branches and wants that overlay to extend into AWS.
6. **Application access**: See [Remote Access](remote-access.md) for AWS Verified Access and AWS Client VPN guidance.

### Existing environments

Organizations running established hybrid patterns have working foundations that don't need to be replaced:

1. **AWS Direct Connect** remains the foundation. If circuits are terminated on virtual private gateways rather than Transit Gateway or AWS Cloud WAN, evaluate consolidating onto a hub through a Direct Connect gateway as the environment grows.
2. **AWS Interconnect - last mile** can attach to your existing Direct Connect gateway if every virtual private gateway or Transit Gateway associated with it is in the Interconnect's local Region. Cloud WAN associations have no such limit.
3. **AWS Site-to-Site VPN** remains fully supported. Consider Large tunnels for high-throughput sites. Accelerated VPN for distant sites means creating a replacement connection on a Transit Gateway and moving the customer gateway to it, because acceleration can't be turned on for an existing connection.
4. **Partner-based Direct Connect to another cloud** keeps working and should not be ripped out for its own sake. Before renewing cross-connects or increasing capacity, review current cross-cloud flows and remove repeated or unused transfers. Evaluate AWS Interconnect - multicloud for new multi-cloud pairs or when existing cross-connects come up for renewal.
5. **SD-WAN integrations** on Transit Gateway Connect can migrate incrementally to Cloud WAN when multi-Region management complexity grows; Cloud WAN peers with existing Transit Gateways, so SD-WAN traffic doesn't have to move all at once.
6. **AWS Client VPN** can coexist with AWS Verified Access during migration. See [Remote Access](remote-access.md) for the recommended migration path.
