# Internet Connectivity

!!! info "Prerequisites"
    This section assumes familiarity with [Amazon VPC](../foundation/vpc.md), [Subnets](../foundation/subnets.md), and the [Within AWS connectivity](within-aws.md) services (AWS Transit Gateway and AWS Cloud WAN in particular). Review those topics first if you're new to AWS networking fundamentals.

Internet connectivity covers two distinct concerns, and the right pattern for each depends on different criteria. **Ingress connectivity** brings external clients to your AWS-hosted applications — through Amazon CloudFront's edge locations, AWS WAF evaluating requests against managed rule groups, and per-VPC load balancers that scale automatically. **Egress connectivity** lets your AWS resources reach external services — through NAT gateways processing IPv4 traffic at up to 100 Gbps per gateway with per-GB processing charges (see [NAT gateway pricing](https://aws.amazon.com/vpc/pricing/)), or through egress-only internet gateways that provide free, unlimited IPv6 outbound access. The decisions you make for one rarely apply cleanly to the other, so this page treats them separately.

The cross-cutting choice in both directions is **centralized vs. decentralized**: do you concentrate ingress or egress through a shared VPC and a network team, or distribute it per workload to the teams that own each application? The right answer differs by direction. For ingress, decentralized is the preferred default and centralized is reserved for specific cases. For egress, the choice is genuinely a trade-off across cost, operational ownership, and where the inspection point sits, and there is no single right answer. For the recommended architecture combining these patterns, see [Building your internet connectivity stack](#building-your-internet-connectivity-stack) at the end of this page.

![Internet ingress and egress overview showing Ingress (decentralized preferred, centralized option, edge services) and Egress (IPv6 decentralized, IPv4 pattern choice, filtering)](../assets/connectivity/internet-ingress-egress.png)
/// caption
Internet ingress and egress — [Drawio Source](../assets/connectivity/internet-ingress-egress.drawio)
///

For ingress, the decentralized pattern keeps each application's internet entry point in the VPC and account that owns the workload. Application teams manage their own load balancers, certificates, and scaling decisions; failure of one team's ingress does not affect others. Centralized protection is still applied uniformly through CloudFront, AWS WAF, and per-VPC layer-3/4 inspection (AWS Network Firewall, or [Gateway Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html) with third-party firewall appliances) — all managed centrally through [AWS Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html). The AWS edge effectively becomes a centrally-managed, globally-distributed perimeter, removing the historical reason to route every flow through a shared regional ingress VPC. Centralized ingress through a shared VPC remains an option, but it adds load-balancer chaining, extra traffic processing cost, and shared-VPC blast radius without delivering protection that the cloud-native decentralized pattern doesn't already provide.

For egress, the AWS-native choice is more nuanced and splits by IP version. **AWS-native IPv6 egress is decentralized by design**: each VPC reaches the internet through its own egress-only internet gateway, and there is no managed NAT66 to centralize. Routing IPv6 through an external security provider is the exception; when the provider supports IPv6, both address families can use Transit Gateway or AWS Cloud WAN. **IPv4 egress** is the genuine 50-50 choice. Centralizing IPv4 collapses per-VPC [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) and inspection endpoints into one shared egress VPC, but adds Transit Gateway or AWS Cloud WAN data-processing charges on every flow and concentrates operational ownership on a central team. Decentralizing IPv4 keeps each VPC self-contained with no transit-network charges, but each VPC pays for its own NAT gateway and (where required) per-VPC inspection. Uniform policy is achievable in either pattern.

## Ingress connectivity

Ingress is how external clients reach applications you host in AWS. The two architectural patterns are **decentralized** (each application owns its own internet entry point) and **centralized** (a shared ingress VPC fronts multiple applications). For most environments, decentralized is the right default. Centralized ingress is justified for specific cases, not as a generic best practice.

The patterns are largely independent of the protocol, but the services that implement each pattern differ for **L7 traffic** (HTTP, HTTPS, and gRPC web applications, REST APIs, and other application-layer workloads) versus **L4 traffic** (TCP and UDP services where the load balancer must forward without HTTP-aware decoding, including gaming, financial trading, custom protocols, and services that must preserve client IPs end-to-end). Each subsection that follows calls out the relevant services for both traffic classes.

!!! note "Baseline DDoS protection"
    [AWS Shield](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html) Standard is automatically applied at no charge to every public-facing AWS endpoint (CloudFront distributions, Global Accelerator, ALBs, NLBs, Route 53, AWS API endpoints), regardless of whether you adopt a decentralized or centralized ingress pattern. The patterns below focus on application-layer protection and traffic shaping; baseline volumetric DDoS defense is already in place.

### Decentralized ingress (preferred)

In a decentralized model, each VPC that hosts an internet-facing application also owns its ingress. Application teams choose the load balancer or API endpoint that fits their workload, manage their own TLS certificates through AWS Certificate Manager, and scale ingress independently of every other workload. The blast radius of any ingress misconfiguration is bounded to that application.

A common concern with decentralized ingress is whether per-team ownership creates a security gap. It does not. Central, uniform protection still applies in front of every workload, but it does so at the AWS edge rather than through a shared ingress VPC:

* For L7 traffic, [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) and [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) apply a consistent rule baseline at every distribution.
* For L4 traffic, **per-VPC firewall endpoints** in each workload VPC inspect ingress traffic between the internet gateway and the workload's entry point. The two options are [AWS Network Firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) for an AWS-managed firewall, or Gateway Load Balancer fronting a fleet of third-party firewall appliances. In either case, the rule sets are centrally defined.

In both cases, the protection is centrally defined and centrally managed; the data plane is what's distributed. The AWS edge and the per-VPC firewall endpoints together act as a fully distributed, centrally managed perimeter (the role a DMZ plays in a traditional network) without the operational cost of routing every flow through a shared regional VPC.

**Why decentralized is recommended**:

<div class="grid cards" markdown>

*   :material-shield-check: **Bounded failure domain**

    ---

    A misconfigured listener, an exhausted target group, or an expired certificate affects one application, not every internet-facing workload in the organization.

*   :material-account-group: **Team autonomy and ownership**

    ---

    The application team that builds the workload also operates its ingress, with no cross-team dependency to coordinate routine changes.

*   :material-trending-up: **Independent scaling**

    ---

    Each application's ingress scales to its own traffic profile, without one team's traffic spike degrading another's.

*   :material-tune: **Per-workload tuning, central protection**

    ---

    Certificates, listener policies, and target groups are tuned per application, while CloudFront, AWS WAF, and per-VPC firewall inspection deliver consistent edge-and-VPC protection across the organization.

*   :material-routes: **Simpler routing**

    ---

    Clients reach the application through CloudFront or directly through DNS; no transit hop, no shared VPC dependency, no traffic-flow complexity to debug.

</div>

#### L7 traffic: CloudFront and AWS WAF in front of each origin

For L7 traffic, the recommended pattern is **Amazon CloudFront and AWS WAF in front of each origin**. Each application team owns its origin, which CloudFront supports through three origin types: an Amazon S3 bucket (for static content); a **VPC origin** pointing at a private (non-internet-facing) [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) (ALB), [Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) (NLB), or EC2 instance inside the workload's VPC; or a **custom origin** for any HTTP/HTTPS public endpoint. CloudFront and AWS WAF are managed centrally and applied uniformly across distributions: CloudFront terminates TLS at the edge and concentrates protection (AWS WAF, HTTP/3, edge TLS) close to the user, while AWS WAF evaluates each request against managed rule groups, custom rules, and rate limits before traffic ever reaches the origin VPC.

**L7 ingress best practices**:

* **Use [CloudFront VPC Origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) as the default for VPC-hosted workloads**. VPC Origins lets CloudFront connect to a private ALB, NLB, or EC2 instance with no public IP and no public-subnet hosting; CloudFront becomes the only path in. Cross-account VPC origins are supported through AWS Resource Access Manager (RAM). Use this for any new VPC-hosted L7 workload fronted by CloudFront, and consider migrating existing public origins.
* **Terminate TLS at CloudFront and at the origin load balancer**, not at the application. ACM-issued certificates are free, auto-renewing, and centrally auditable. Re-encrypt CloudFront-to-origin only when the workload's compliance baseline requires end-to-end TLS.
* **Manage AWS WAF centrally with AWS Firewall Manager**. A single Firewall Manager policy applies a consistent baseline across every CloudFront distribution and ALB in the organization, while application teams can layer their own per-workload rules on top.
* **Pick the right backend service for the workload**. ALB suits most HTTP/HTTPS web applications, REST APIs, and gRPC services; [Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) suits API-first workloads that benefit from request validation, throttling, and authorization built into the ingress layer.

#### L4 traffic: per-VPC entry points with edge or in-VPC protection

Some workloads cannot use HTTP-aware ingress and need a layer-4 entry point that preserves the client's source IP and protocol exactly: real-time gaming, voice, video, and trading workloads where adding an HTTP layer adds latency or breaks the protocol; workloads that authenticate the client by source IP end-to-end; services using protocols other than HTTP/HTTPS (custom binary protocols, MQTT, SMTP, database protocols exposed to authorized clients); and high-throughput TCP or UDP that must forward without protocol decoding.

The default building blocks are NLB for layer-4 TCP, UDP, and TLS termination at very high throughput with client-source-IP preservation by default, and [AWS Global Accelerator](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html) for TCP and UDP workloads that benefit from anycast static IPs and the AWS global edge network for clients distributed across continents.

The same goal as L7 (per-workload ownership with central protection) applies, but the security mechanisms differ depending on which entry point is in front:

* **Internet-facing NLB (traffic enters the VPC through the internet gateway)**: deploy per-VPC firewall endpoints in dedicated firewall subnets and insert them between the internet gateway and the NLB through VPC ingress routing. The IGW edge route table directs incoming traffic to the firewall endpoints first, then to the NLB and workload subnets. The firewall layer is either AWS Network Firewall or Gateway Load Balancer fronting a fleet of third-party firewall appliances, with rule sets managed centrally.
* **AWS Global Accelerator in front of an internal NLB, ALB, or EC2 endpoint**: traffic from Global Accelerator is delivered to the endpoint over the AWS internal network rather than through the customer's internet gateway, so the IGW + ingress-routing pattern above does not apply. The protections that apply are AWS Shield Standard (built into Global Accelerator), client-IP preservation (which lets you write security group rules using real client IPs at the NLB or EC2 endpoint), security groups directly on the NLB, and AWS WAF when the endpoint is an ALB. If deeper stateful inspection is required, place the inspection layer inside the VPC between the load-balancer subnets and the workload subnets through subnet-level routing, rather than at the IGW.

In both cases, what's centralized is the policy and what's distributed is the data plane.

**L4 ingress best practices**:

* **Deploy NLBs across multiple Availability Zones** with cross-zone load balancing turned on (it is off by default for NLB). Cross-zone evens out the load when client distribution is uneven across zones.
* **Use TLS listeners on NLB only when the workload genuinely needs TCP-level TLS**. For HTTPS workloads, ALB's HTTP-aware termination (typically behind CloudFront) is operationally simpler.
* **Be deliberate about source IP preservation**. NLB preserves client IP by default, which means backend security groups must permit the client IP range, not just the load balancer's address. Choose the load balancer that matches what the application needs.
* **Front NLBs with Global Accelerator for global L4 audiences**. Global Accelerator's anycast IPs reduce the impact of internet path variability for distant clients, in the same way CloudFront does for L7 traffic. When you use Global Accelerator, enable client IP preservation on the endpoint so that security groups can apply IP-based rules using real client IPs.
* **Match the inspection pattern to the entry point**. Per-VPC AWS Network Firewall or GWLB-with-third-party-firewall endpoints work when traffic enters through the internet gateway (NLB-direct ingress). When Global Accelerator is the entry point, rely on edge protections (Shield Standard, client IP preservation, security groups, AWS WAF on ALB endpoints) and place any deeper inspection inside the VPC between the load-balancer and workload subnets.

### Centralized ingress

Centralized ingress sends external traffic into a shared ingress VPC first, where it passes through inspection or shared TLS termination, and is then forwarded into the correct application VPC over the internal network (Transit Gateway or AWS Cloud WAN). The two common implementations are a shared ALB or NLB in an ingress VPC with backend targets in the workload VPCs, or Gateway Load Balancer with third-party firewalls in front of that shared load balancer.

!!! danger "Rarely the right pattern in AWS"
    Centralized ingress is an on-premises mental model (a perimeter DMZ that all inbound traffic must traverse) applied to a cloud environment where the same security goals are better met by the decentralized + CloudFront + AWS WAF + VPC Origins pattern described above. Per-VPC firewall endpoints (AWS Network Firewall or Gateway Load Balancer with third-party firewall appliances) managed centrally through Firewall Manager achieve the same outcome at L4. In both cases, the protection is centrally defined and centrally managed; what's distributed is the data plane, which is exactly what makes the cloud-native pattern work.

The trade-offs of centralized ingress in AWS are real:

<div class="grid cards" markdown>

*   :material-link-variant: **Load-balancer chaining**

    ---

    Cross-VPC ELB target groups are **IP target only** (the instance and ALB target types are same-VPC). To deliver traffic from the shared ingress VPC to dynamic workload backends, each workload VPC typically runs its own internal NLB (and ALB for L7 traffic) to give the shared LB a stable IP target. The traffic path becomes client → edge → ingress VPC ALB/NLB → IP target across Transit Gateway or AWS Cloud WAN → workload VPC NLB → ALB (if L7) → workload compute. Each hop is another component to size, another failure mode to debug, and another place where target groups, listener rules, and certificates have to stay in sync.

*   :material-cash-multiple: **Extra traffic processing cost**

    ---

    Traffic is processed by the ingress load balancer, by the inspection layer, and by Transit Gateway or AWS Cloud WAN data processing on top of the workload-side load balancer. The decentralized pattern processes the same flow once at CloudFront and once at the origin.

*   :material-bullseye-arrow: **Shared-VPC blast radius**

    ---

    A change in the ingress VPC affects every consuming application. Maintenance windows, change management, and rollback procedures all become organization-wide rather than per-team.

*   :material-account-cog: **Operational ownership concentration**

    ---

    The network team that runs the ingress VPC becomes a coordination bottleneck for every application that wants to expose something to the internet, which works against application team velocity.

</div>

These trade-offs are not theoretical; they're the most common reasons centralized ingress deployments are eventually broken back up.

!!! info "When centralized ingress is justified"
    Before adopting it, confirm that one of these specific drivers genuinely applies and that the decentralized pattern does not satisfy it:

    * **A specific compliance baseline mandates a particular proxy layer** that is not available natively in front of CloudFront, or it does not allow the per-VPC firewall architecture.
    * **Centralized TLS termination with a private CA** is required across all internet-facing services, and re-issuing per-application certificates is not acceptable.
    * **A single, audited internet-exposed surface** is mandated as a policy choice, independent of the technical security outcome.

    When none of these apply, decentralized ingress is the right choice. It delivers the central protection that motivates the centralized pattern in the first place, without the operational cost of a shared ingress VPC.

!!! tip "If you do adopt centralized ingress"

    * **Apply the inspection at the centralized layer, not again downstream**. AWS WAF on the shared ALB, or firewall insertion (AWS Network Firewall or Gateway Load Balancer with third-party firewall appliances) between the internet gateway and the shared NLB, gives you the central protection that motivates the centralized pattern. Inspecting a second time as traffic crosses Transit Gateway or AWS Cloud WAN into the workload VPCs does not add real security (the traffic has already been inspected) and it adds another inspection layer's cost and operational surface for every flow.
    * **Watch ALB and NLB quotas at the shared layer**. The load balancers themselves scale automatically, but their per-LB quotas are now consumed by every application sharing the ingress, and a single application onboarding can push the shared LB past a limit. Track quota usage per ingress LB in CloudWatch and request limit increases proactively rather than at the moment a workload onboarding fails.
    * **Treat changes to the ingress VPC with strict change control**. The ingress VPC is now the single internet entry point for many applications, so any change that affects routing, listener rules, certificates, or inspection policy has organization-wide blast radius. Use peer review, staged releases (lower-environment ingress first, production last), canary or weighted-target deployments where the ingress LB allows it, and automated rollback paths. The goal is to keep the centralized layer dynamic enough for routine onboarding while still preventing a single change from becoming a multi-application incident.

## Egress connectivity

Egress is how AWS resources reach external services on the internet. The shape of the egress decision depends on which IP version the workload uses, because IPv4 and IPv6 have fundamentally different egress paths in AWS:

* **For IPv6, egress is naturally decentralized**. Each VPC reaches the internet through its own [egress-only internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html), which is the IPv6 equivalent of "private subnet plus NAT": outbound-only, free of per-gigabyte charges, with no NAT in the data path. There is no AWS managed NAT for IPv6, and the egress-only internet gateway is local to its own VPC (a workload in VPC A cannot route IPv6 traffic through VPC B's egress-only internet gateway). The decentralized vs centralized debate that follows applies almost entirely to IPv4.
* **For IPv4, egress requires NAT**, and that opens a real architectural choice: run a NAT gateway in each workload VPC (decentralized) or send IPv4 egress through a shared egress VPC over Transit Gateway or AWS Cloud WAN (centralized). This is a genuine 50-50 trade-off across three dimensions, and there is no single right answer for every organization.

The IPv4 trade-offs:

* **Cost**: every flow has a cost shape. In a decentralized model, each workload VPC runs its own NAT gateway and (if used) its own AWS Network Firewall or Gateway Load Balancer endpoints, so per-VPC hourly fees and processing charges accumulate. Centralizing collapses those into a single egress VPC, but every flow now also incurs Transit Gateway or AWS Cloud WAN data-processing charges on the way to that VPC. Which pattern is cheaper depends on how many VPCs you run and how much they egress.
* **Operational ownership**: who runs the NAT gateways, who pays the bill, who handles tickets when egress is broken. Centralizing concentrates this on a network or platform team; decentralizing pushes it to each application team.
* **Where the inspection point sits**: a decentralized data plane can still enforce one uniform policy through the use of multiple AWS Network Firewall or Gateway Load Balancer endpoints (a single firewall fleet) and Route 53 DNS Firewall (for outbound domain rules). Centralizing collapses that into one physical inspection layer in one VPC. Both deliver consistent policy; they differ in whether the inspection point is logical (one set of managed rule sets distributed across VPCs) or physical (one shared appliance fleet that every flow traverses).

The right answer depends on which of these dimensions matters most for your organization. The subsections that follow walk through each pattern and the design choices that come with it.

The first decision in any egress strategy, regardless of IP version or pattern, is to **reduce egress volume before deciding where to NAT it**. AWS API traffic that goes through a NAT gateway to reach a public AWS endpoint is the most common avoidable cost: gateway [VPC endpoints (AWS PrivateLink)](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) for Amazon S3 and Amazon DynamoDB are free, and interface VPC endpoints for the AWS services your workloads use most (STS, KMS, ECR, Systems Manager, CloudWatch Logs, and others) keep that traffic private. This applies whether you choose centralized or decentralized egress; it removes traffic from the egress path entirely.

### Choose between regional and zonal NAT gateway (IPv4)

For IPv4 egress, before choosing decentralized vs centralized, decide which NAT gateway availability mode to use. AWS NAT gateway has two modes: the **zonal** mode (one NAT gateway per Availability Zone, in a public subnet, with route table entries directing each Availability Zone's private subnets through its local NAT gateway), and the newer **regional** mode (a single NAT gateway ID that automatically expands and contracts across Availability Zones based on workload presence, with no public subnet required and higher per-AZ IP and port limits).

The recommendation is straightforward:

* **For greenfield deployments, default to regional NAT gateway**. A single NAT gateway ID across all Availability Zones simplifies route table design, removes the requirement to maintain a public subnet per Availability Zone (which removes a class of accidental-exposure risks), and scales IP allocation per Availability Zone without manual re-provisioning. Regional NAT gateway is the recommended option for new VPCs.
* **For existing deployments running zonal NAT gateways, there's no compelling reason to migrate**. Zonal NAT gateways continue to be fully supported, and the operational benefit of switching is small for an environment that already has the routing and public subnets in place. Pick up regional NAT gateway for new VPCs as you create them and let the existing ones run.
* **For private NAT (NAT gateway in a private subnet for hybrid use cases), keep using zonal mode**. Regional NAT gateway is recommended for general egress; private connectivity scenarios still rely on the zonal model.

This choice is independent of whether you run IPv4 egress decentralized or centralized; it's a NAT gateway availability-mode decision that applies in either pattern.

### Decentralized IPv4 egress

In a decentralized IPv4 model, each VPC that needs internet egress runs its own NAT gateway and its own egress policy. Traffic from private subnets reaches the public internet through that VPC's internet gateway directly, with no transit hop and no shared dependency. This is the same shape as the IPv6 path (per-VPC egress, no transit-network processing), which means a dual-stack workload can use a single VPC-local pattern for both IP versions.

Best practices:

* **Deploy AZ-redundant NAT capacity**. With regional NAT gateway, this is automatic. With zonal NAT gateways, deploy one per Availability Zone and route each Availability Zone's private subnets through its local NAT gateway. A single zonal NAT gateway is a single point of failure for egress in that VPC; an AZ-aware zonal design removes that risk and keeps cross-zone data transfer to a minimum.
* **Use VPC endpoints to reduce NAT gateway traffic**. Gateway endpoints for S3 and DynamoDB cost nothing and remove that traffic from the NAT path entirely. Interface endpoints for high-traffic AWS services often pay for themselves in NAT processing fees.
* **Apply egress policy at the VPC layer**. Security groups on the workload, route tables that direct only required CIDRs to the NAT path, and NACLs as a coarse second layer. For destination-based filtering (specific domains or IPs), use Route 53 DNS Firewall, AWS Network Firewall, or Gateway Load Balancer with a third-party firewall in the workload VPC, with rule sets managed centrally through AWS Firewall Manager.

### Centralized IPv4 egress

In a centralized IPv4 model, a shared egress VPC fronts internet egress for many workload VPCs. IPv4 traffic from a workload VPC routes through Transit Gateway or AWS Cloud WAN to the egress VPC, then through a NAT gateway to the internet. The egress VPC typically also hosts shared filtering (AWS Network Firewall, Gateway Load Balancer with a third-party firewall) so that a single egress policy is enforced for every workload. This pattern applies to IPv4 only — IPv6 egress remains decentralized in every consuming VPC because the egress-only internet gateway is per-VPC and AWS does not offer a managed NAT66 alternative.

Best practices:

* **Run the egress VPC as a shared service** owned by the network or platform team. Application teams don't modify the egress VPC; they consume it through Transit Gateway or AWS Cloud WAN attachments.
* **Use one egress VPC per AWS Region** at minimum. Routing egress across Regions to a single global egress VPC is rarely worth the cost and latency. With AWS Cloud WAN, the per-Region egress VPCs can still be governed by a single network policy.
* **Place the inspection layer before NAT in the egress path**. The typical layout is: workload VPC → Transit Gateway or AWS Cloud WAN → AWS Network Firewall or Gateway Load Balancer with a third-party firewall in the egress VPC → NAT gateway → internet gateway. With a routed firewall, inspecting before NAT preserves the original VPC source IP, which matters for per-VPC policy and forensic analysis. With a Transit Gateway [network function attachment](within-aws.md#attach-inspection-using-a-network-function-attachment), the firewall moves out of the egress VPC: workload VPC → Transit Gateway → network function attachment → Transit Gateway → egress VPC with only the NAT gateway → internet gateway. Inspection still happens before NAT, but traffic sent from the firewall back to the transit gateway adds a Transit Gateway data-processing charge in each direction ([pricing](https://aws.amazon.com/transit-gateway/pricing/)).
* **When VPCs with overlapping CIDR blocks need centralized egress, use an AWS Network Firewall [NAT/Proxy firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy.html)**. Workload VPCs reach it through [VPC endpoint associations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy-managing.html), not routing, and it translates traffic after inspection, so overlapping VPCs can share one egress point and one set of egress IP addresses. Because the source IP is replaced, write per-VPC rules on the [VPC of the firewall endpoint](https://docs.aws.amazon.com/network-firewall/latest/developerguide/stateful-rule-groups-endpoint-vpc.html) that the traffic entered through. A NAT/Proxy firewall can't attach to a transit gateway or AWS Cloud WAN, so when those attachments are the access path, use a routed firewall.
* **Deploy the shared inspection layer AZ-redundantly**. Both AWS Network Firewall and a GWLB-fronted third-party firewall fleet support multi-AZ deployment; use it. A single-AZ inspection layer is a single point of failure for every workload that consumes the egress VPC.
* **Alarm on the inspection layer's drop and pass counts** in addition to throughput. A surge in drops often signals that a consuming workload changed its egress profile, and noticing that quickly is the difference between fixing a misconfigured policy and chasing a confused application team.
* **Document the operational ownership boundary**. Application teams should know what egress operations they own (their workload's outbound traffic profile, the allow-list they request) versus what the central team owns (inspection rules, policy enforcement).

### Comparing decentralized vs centralized IPv4 egress

Unlike ingress, where decentralized is almost always the right default, IPv4 egress is a genuine 50-50 decision driven by organizational factors as much as technical ones. The table below compares the AWS-native patterns; the external-provider variant described next is centralized but has its own routing, source-identity, and cost decisions. Remember that the AWS-native decision is IPv4-only — IPv6 egress through an egress-only internet gateway is decentralized.

| Dimension | Decentralized IPv4 egress | Centralized IPv4 egress |
| --- | --- | --- |
| **Per-VPC cost overhead** | Each VPC pays for its own NAT gateway and, if used, its own AWS Network Firewall or Gateway Load Balancer endpoints. Direct IGW exit avoids transit data-processing charges | The shared egress VPC absorbs NAT and inspection-endpoint costs, but every flow adds Transit Gateway or AWS Cloud WAN data processing. With a NAT/Proxy firewall, each workload VPC pays for its endpoint association (hourly and per GB) instead, and the firewall's NAT gateways add no NAT charges for traffic the firewall processes ([pricing](https://aws.amazon.com/network-firewall/pricing/)) |
| **Operational ownership** | Each application team owns its own egress path, allow-list, and bill | Network or platform team owns the egress VPC; application teams consume it as a shared service |
| **Inspection-point placement** | Centralized by management plane, distributed in the data plane: AWS Network Firewall and Gateway Load Balancer rule sets are managed centrally, and [Route 53 DNS Firewall](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html) applies a single set of domain rules across every VPC. The same uniform policy can be enforced without forcing every flow through one egress VPC | Centralized in both planes: one inspection layer in one egress VPC sees every flow. Useful when the security baseline mandates a single physical inspection point rather than a logical one |
| **Failure domain** | An egress issue affects one VPC | An egress issue or change in the shared egress VPC affects every consuming workload |
| **Inspection coverage** | Per-VPC AWS Network Firewall or Gateway Load Balancer with third-party firewall, only where the workload requires it | One shared inspection layer in the egress VPC, applied uniformly to every flow. A NAT/Proxy firewall reached through VPC endpoint associations also serves VPCs with overlapping CIDRs |
| **Dual-stack consistency** | IPv4 and IPv6 both exit per-VPC, so the egress shape is identical for both protocols and the workload VPC owns both paths | IPv4 traverses Transit Gateway or AWS Cloud WAN to the shared egress VPC; IPv6 still exits per-VPC through the egress-only internet gateway. Operators run two different egress patterns at once for a dual-stack workload |
| **Latency overhead** | Direct IGW exit, no transit hop | Adds a Transit Gateway or AWS Cloud WAN hop and inspection processing on every IPv4 flow |
| **Best fit** | Smaller environments, team-autonomy organizations, latency- or throughput-sensitive workloads, IPv6-first or dual-stack workloads where a single egress shape is preferred, applications that need fundamentally different egress policies from each other | Cost pressure at scale (dozens or hundreds of VPCs) for IPv4 traffic, mandatory single physical inspection point for IPv4, central security ownership, organizations where IPv4 egress is run as a shared platform service |

### External security-provider egress

Use an external secure access service edge (SASE) or proxy provider as the routed egress path when the organization already relies on that provider to enforce one internet policy across AWS, other clouds, and on-premises sites. For AWS-only requirements, NAT gateway with AWS Network Firewall (routed or NAT/Proxy) or Gateway Load Balancer avoids the additional tunnels and provider dependency.

This pattern is bounded by per-tunnel throughput and per-attachment route quotas; check the current [Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html), [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html), and [Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-quotas.html) quotas. It is not the right choice when the provider paths cannot carry sustained egress or when the extra provider hop exceeds the workload's latency budget.

!!! note "Managed option in preview: workload egress through SSE connect"
    [Amazon VPC SSE connect](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) is generally available for [workforce access](remote-access.md#partner-sse-solutions); workload egress through it, which replaces the tunnels below, is in preview. Keep the self-built design, and evaluate SSE connect if your provider is [supported](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-getting-started.html).

    Both use the same attachment, so enabling workforce access installs the provider's `0.0.0.0/0` and `::/0` wherever it propagates (Transit Gateway) or has a `send-to` (Cloud WAN), and egress from those VPCs through the hub moves to the provider. On Transit Gateway, keep static defaults for both address families to your egress VPC. On Cloud WAN, keep `send-to` off segments whose egress must not change. See [where the default routes land](remote-access.md#decide-where-the-providers-default-routes-land).

Treat the provider path as a centralized egress variant. Site-to-Site VPN provides the internet-based path. Connect applies only when the provider edge is reached through a VPC-hosted appliance or Direct Connect transport; it is not an internet-facing replacement for VPN.

| Decision | Recommended design | Why |
| --- | --- | --- |
| **Routing boundary** | With Transit Gateway, use a dedicated external route table in each Region. With Cloud WAN, use one external segment across the required edge locations and routing policy that prefers each Region's local provider path, with remote paths at lower preference for failover | Internet-bound traffic has a different trust boundary and route policy from on-premises traffic |
| **Route exchange** | Learn the default route from the local provider path and advertise only that Region's return prefixes to the provider, preferably as a regional summary | Advertising the same broad return summary through every Region lets the provider return traffic through a different Region, breaking symmetry and stateful inspection |
| **Source identity** | Preserve source addresses when the provider applies policy or reporting per workload. If route scale matters more, source NAT in a regional egress VPC reduces the return advertisement to one translated prefix | Source NAT simplifies routing but removes the original workload address from the provider's policy and logs |
| **Resilience and monitoring** | Use paths to separate provider points of presence, with ECMP for equal paths or BGP preference for active/standby. Alarm on [`TunnelState`](../observability/service-monitoring.md), inspect AWS-side routes in the associated Transit Gateway route table or Cloud WAN routing information, and verify final advertisements in the provider's BGP view | When a provider location withdraws its routes, BGP moves traffic to the next preferred path; monitoring must confirm that the surviving path has the right routes and capacity |
| **IPv6** | If provider inspection is required, route both IPv4 `0.0.0.0/0` and IPv6 `::/0` to the hub. Site-to-Site VPN requires separate connections for the two address families; Connect exchanges both with MP-BGP | An IPv6 `::/0` route to an egress-only internet gateway leaves directly from the VPC and bypasses the provider |
| **Cost** | Compare attachment and tunnel hours, Transit Gateway or Cloud WAN processing, provider charges, source NAT, [data transfer out](https://aws.amazon.com/vpn/pricing/), and cross-Region transfer with the equivalent AWS-native regional egress design | The provider path replaces some AWS inspection components but adds transit, provider, and data-transfer costs |

The [Hybrid and Multi-Cloud Connectivity](hybrid-multicloud.md) page covers VPN and Connect attachment design; [Connectivity Within AWS](within-aws.md) covers the route-table, segment, and Cloud WAN routing-policy controls used by this pattern.

### Choose a NAT option by traffic pattern

Choose the NAT option from the traffic pattern, not from the service you already run: each option translates at a different place, with a different translation type, and the options overlap just enough to be confused. The default rule is to translate once, as close to the workload as the requirement allows, and to prefer IPv6 where it is already enabled so that NAT carries only the IPv4 remainder.

| Traffic pattern | Recommended option | Where translation happens | Translation type | Address the destination sees | Original source IP visible to inspection |
| --- | --- | --- | --- | --- | --- |
| **Private IPv4 workloads reach the internet from one VPC** | [NAT gateway](#choose-between-regional-and-zonal-nat-gateway-ipv4) (regional by default) | In the VPC | Many-to-one | The NAT gateway's public address | Yes, when inspection sits before the NAT |
| **Many VPCs share one egress point** | NAT gateway in a shared egress VPC, reached through Transit Gateway or AWS Cloud WAN ([centralized egress](#centralized-ipv4-egress)) | In the egress VPC | Many-to-one | The egress NAT gateway's public address | Yes, with a routed firewall before the NAT |
| **Many VPCs with overlapping CIDRs share one egress point and one set of allow-listed source addresses** | Network Firewall [NAT/Proxy firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy.html) reached through VPC endpoint associations | In the firewall's VPC, after inspection | Many-to-one | The firewall's NAT gateway addresses | Yes, the firewall filters before its NAT gateways translate. Overlapping VPCs can send the same address, so scope per-VPC rules by endpoint VPC |
| **Workloads on a non-routable secondary CIDR reach other VPCs or on premises** | Private NAT gateway in a routable subnet (see [Use secondary CIDRs strategically, not as a crutch](../foundation/cidr.md#use-secondary-cidrs-strategically-not-as-a-crutch)) | In the VPC | Many-to-one | The private NAT gateway's routable address | Yes, when inspection sits before the NAT |
| **Reach an inherited overlapping network** | Managed 1:1 NAT on a Transit Gateway or Cloud WAN attachment (see [Never overlap CIDR blocks across VPCs you might connect](../foundation/cidr.md#never-overlap-cidr-blocks-across-vpcs-you-might-connect)) | At the attachment | Static 1:1 | The mapped, non-overlapping address | Depends on where inspection sits relative to the attachment. Transit Gateway doesn't support 1:1 NAT on Network Function attachments, so check the attachment type first |
| **IPv6-only workloads reach IPv4-only destinations** | NAT64 and DNS64 on a NAT gateway | In the VPC | Many-to-one, IPv6 to IPv4 | The NAT gateway's public IPv4 address | Yes, when inspection sits before the NAT |
| **IPv6 egress** | [Egress-only internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html), with no NAT | None | None | The workload's own IPv6 address | Yes, nothing translates it |

Automated internet firewall, in preview, runs Network Firewall with native NAT in the internet gateway of each VPC. Don't design around it until it's generally available.

The table doesn't say what breaks, so check each option against its pricing dimensions and its failure mode before you pick it.

| Option | Pricing dimensions | IPv6 behavior | Do not use when, and the failure mode |
| --- | --- | --- | --- |
| **NAT gateway** | Per hour and per GB processed, plus data transfer. A centralized design adds hub data processing on every flow | IPv4 only, except NAT64 | You expect it to serve a private NAT use case. A regional NAT gateway is for public egress, and private NAT stays on the zonal model. A single zonal NAT gateway is a single point of failure for its VPC |
| **NAT/Proxy firewall** | Endpoint hours and per-GB processing, plus the firewall's NAT gateways. See [Network Firewall pricing](https://aws.amazon.com/network-firewall/pricing/) | NAT gateways use IPv4, so IPv6 still exits each VPC through its egress-only internet gateway | You expect to attach an existing NAT gateway, attach the firewall to a transit gateway, or change its VPC and NAT settings later: it creates its own NAT gateways and fixes those settings at creation. Destinations see only the NAT gateway addresses, and overlapping VPCs can send the same source address, so write per-VPC rules on the firewall endpoint's VPC |
| **Private NAT gateway** | Per hour and per GB processed, plus hub processing if traffic crosses Transit Gateway | IPv4 only | You need an inbound path to the translated workloads, or you stack it with other translations. Destinations can't tell workloads apart behind one address |
| **Managed 1:1 NAT** | NAT gateway-hour and per-GB data-processing charges, plus standard data transfer. See [NAT gateway pricing](https://aws.amazon.com/vpc/pricing/) | IPv4 only. IPv6 passes untranslated | You need only outbound access from a large range: 1:1 needs a translated block the same size as each original range, while a private NAT gateway hides the whole range behind a few addresses. It doesn't translate IPv6 ULA ranges, and not every attachment type supports it |
| **NAT64 and DNS64** | NAT gateway hours and processing | Translates IPv6 traffic to IPv4 for IPv6-only workloads | The destination is reachable over IPv6, where the NAT adds cost and a hop |
| **Egress-only internet gateway** | No per-GB processing charge | IPv6 only | You need filtering. It gives direction, not filtering, so pair it with security groups, DNS Firewall, or a firewall |

Avoid stacking translations. NAT at every routing boundary, plus a translated global segment, produces double translation and a shared bottleneck, and each layer hides the true source from the next. Choose between many-to-one and 1:1 by direction: a private NAT gateway hides a non-routable range behind a few addresses for outbound flows only, and [1:1 NAT](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-nat.html) gives bidirectional reach to an overlapping or reused range, including with carrier-grade NAT ranges as NAT CIDRs that extend your address space without renumbering.

***Key insight:*** *Pick the NAT option by the problem: many-to-one for outbound egress, 1:1 when flows must work in both directions across overlapping or reused ranges, a NAT/Proxy firewall for overlapping VPCs behind one inspected egress, and no NAT for IPv6.*

### Combining ingress and egress patterns

Ingress and egress are independent decisions. A workload can use decentralized ingress with centralized egress, or the other way around. The combinations that come up most often:

* **Decentralized ingress + decentralized egress** is the simplest pattern and the typical default for smaller environments and for application teams that want full ownership.
* **Decentralized ingress + centralized egress** is common in larger organizations: each application owns its public-facing entry, but IPv4 egress consolidates to absorb per-VPC NAT and inspection costs into one shared egress VPC.
* **Centralized ingress + centralized egress** appears in compliance-driven environments where both perimeter inspection and a single physical inspection point on outbound traffic are mandated. Both directions then share the same operational dependencies and ownership model.
* **Centralized ingress + decentralized egress** is rare. If perimeter inspection on inbound traffic justifies centralization, the same drivers usually apply to outbound traffic; pure asymmetry is unusual.

## Documentation

The services this page references, grouped by where they appear:

| Service | Role on this page | Documentation |
| --- | --- | --- |
| Amazon CloudFront | Ingress: L7 edge for every workload | [Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| CloudFront VPC Origins | Ingress: private ALB, NLB, or EC2 origin behind CloudFront | [Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) |
| AWS WAF | Ingress: managed L7 protection on CloudFront, ALB, and API Gateway | [Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) |
| Application Load Balancer | Ingress: L7 entry point in the workload VPC | [Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) |
| Network Load Balancer | Ingress: L4 entry point in the workload VPC | [Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html) |
| Amazon API Gateway | Ingress: managed L7 ingress for API-first workloads | [Documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| AWS Global Accelerator | Ingress: anycast static IPs for L4 workloads with global clients | [Documentation](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html) |
| AWS Site-to-Site VPN / Connect | Egress: encrypted or BGP-based connectivity to an external security provider | [VPN documentation](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html) / [Transit Gateway Connect](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-connect.html) / [Cloud WAN Connect](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-connect-attachment.html) |
| NAT gateway | Egress (IPv4): managed NAT, regional or zonal mode | [Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |
| Egress-only internet gateway | Egress (IPv6): per-VPC outbound IPv6 path | [Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html) |
| Route 53 DNS Firewall | Egress: domain-based outbound filtering across VPCs | [Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html) |
| Amazon VPC SSE connect | Egress: managed attachment to an SSE provider (generally available for workforce access; workload egress in preview) | [User Guide](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) |
| VPC endpoints (AWS PrivateLink) | Egress: keeps AWS service traffic off the egress path | [Documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) |
| AWS Network Firewall | Ingress + egress: managed stateful firewall; on egress, a NAT/Proxy firewall also acts as an explicit proxy and performs NAT | [Documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) |
| Gateway Load Balancer | Ingress + egress: transparent insertion point for third-party firewalls | [Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html) |
| AWS Firewall Manager | Ingress + egress: central rule-set management for AWS WAF, Network Firewall, GWLB | [Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html) |
| AWS Shield | Baseline: Shield Standard automatic on every public AWS endpoint; Shield Advanced for higher-tier DDoS | [Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html) |

## Building your internet connectivity stack

Real-world internet connectivity strategies combine choices across two largely independent dimensions: ingress (decentralized vs centralized, per workload) and egress (AWS-native IPv6 stays decentralized; IPv4 is decentralized vs centralized by trade-off; an external provider is a centralized variant). Each decision is made on its own merits.

![Internet connectivity stack showing three tiers: Ingress (edge layer, per-VPC entry point, per-VPC L4 inspection), Egress (IPv6 decentralized, IPv4 pattern choice, volume reduction), and Filtering layer (centrally managed, data-plane options)](../assets/connectivity/internet-stack.png)
/// caption
Internet connectivity stack — [Drawio Source](../assets/connectivity/internet-stack.drawio)
///

### New environments

Organizations building internet connectivity from a clean slate can start with the patterns that scale and stay honest to the cloud-native model:

1. **Decentralized ingress as the default**. Each application team owns its public-facing entry point. Use Amazon CloudFront and AWS WAF in front of L7 workloads (with CloudFront VPC Origins for VPC-hosted backends), and NLB or AWS Global Accelerator in front of L4 workloads. Apply per-VPC AWS Network Firewall or GWLB-with-third-party-firewall endpoints where L4 inspection is required, with rule sets managed centrally through AWS Firewall Manager.
2. **IPv6 through an egress-only internet gateway**. This path is decentralized by design because each VPC owns its gateway. When an external provider must inspect IPv6, use the provider path in item 6 instead.
3. **Regional NAT gateway for IPv4 egress in every new VPC**. Single NAT gateway ID per VPC, no public subnet required, simpler routing. Pick any other NAT option only for a traffic pattern in [Choose a NAT option by traffic pattern](#choose-a-nat-option-by-traffic-pattern).
4. **Reduce IPv4 egress volume from day one**. Gateway VPC endpoints for S3 and DynamoDB in every VPC at no charge. Interface VPC endpoints for the AWS services your workloads call most.
5. **Choose the IPv4 egress pattern based on organizational fit**. Decentralized for team autonomy, dual-stack symmetry, or latency sensitivity. Centralized for cost pressure at scale or a single physical inspection point. Both deliver uniform policy — through AWS Firewall Manager and Route 53 DNS Firewall in the decentralized case, and through the shared inspection layer in the centralized case.
6. **Use an external security provider only when it is already the enterprise policy boundary**. Build regional provider paths with symmetric return routing for both address families; otherwise use the simpler AWS-native design.

### Existing environments

Organizations running established internet connectivity have working patterns that don't need to be replaced:

1. **Existing decentralized ingress** continues to work without change. The CloudFront + AWS WAF + AWS Firewall Manager pattern fits any account topology. Adopt CloudFront VPC Origins on new VPC-hosted L7 workloads as you create them, and consider migrating existing public origins behind CloudFront where the operational windows allow.
2. **Existing centralized ingress through a shared VPC** can keep running where it was adopted for a specific compliance reason. New workloads default to decentralized; centralized stays in place for the workloads that originally required it.
3. **Existing zonal NAT gateways** are fully supported and don't need to be migrated to regional mode. Adopt regional NAT gateway as the default for new VPCs as they're created, and let the existing zonal deployments run.
4. **Existing centralized IPv4 egress VPCs** keep their role. Add Route 53 DNS Firewall and AWS Firewall Manager-managed rule sets across the consuming VPCs to extend uniform policy enforcement to traffic that doesn't need to traverse the centralized inspection layer (DNS-based filtering, per-workload rules).
5. **Existing external security-provider egress** can remain where it is the enterprise policy boundary. Before expanding it, verify regional return routing, source-identity requirements, IPv6 coverage, and failover between provider locations.
6. **Plan IPv6 adoption deliberately**. AWS-native IPv6 egress is decentralized through an egress-only internet gateway. If an external provider must inspect IPv6, route `::/0` to the same Transit Gateway or AWS Cloud WAN path as IPv4 instead of creating a VPC-local bypass.
