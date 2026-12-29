# Connectivity Within AWS

!!! info "Prerequisites"
    This section assumes familiarity with [Amazon VPC](../foundation/vpc.md), [CIDR Planning](../foundation/cidr.md), and [AWS Organizations](../foundation/organizations.md). Review those topics first if you're new to AWS networking fundamentals.

Connecting VPCs and services within AWS is rarely a single-service decision. AWS provides six connectivity services that operate at different layers — from AWS Cloud WAN managing global topology across 30+ Regions through a single declarative policy, to Amazon VPC Lattice handling service-to-service HTTP/gRPC communication with IAM-based auth and no CIDR coordination, to VPC Peering providing zero-cost same-Region data transfer between specific VPC pairs. A mature AWS network combines multiple services simultaneously, each at the layer where it provides the most value: network-level connectivity (how VPCs route traffic to each other), application-level service communication (how services discover and talk to each other), and private resource access (how workloads reach specific network resources like databases).

![Within-AWS connectivity layers showing Application and Resource Connectivity (VPC Lattice, VPC Resources, PrivateLink) and Network Connectivity (Cloud WAN, Transit Gateway, VPC Peering)](../assets/connectivity/within-aws-layers.png)
/// caption
Within-AWS connectivity layers — [Drawio Source](../assets/connectivity/within-aws-layers.drawio)
///

At its simplest, connecting two VPCs can be as straightforward as a [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) connection: direct, low-cost, and effective for point-to-point communication. As the number of VPCs and accounts grows, a hub-and-spoke model with [AWS Transit Gateway](https://aws.amazon.com/transit-gateway/) centralizes routing and simplifies management within a Region. When the network requires consistent segmentation policies, automated attachment operation, and centralized governance, [AWS Cloud WAN](https://aws.amazon.com/cloud-wan/) brings that under a single, policy-driven control plane. This applies whether you operate in one Region or many. AWS Cloud WAN's network policy defines your topology declaratively, so adding VPCs, enforcing segment isolation, and managing routing happens through policy changes rather than manual configuration across individual Transit Gateways.

On the application side, [AWS PrivateLink](https://aws.amazon.com/privatelink/) provides private access to AWS services and lets you expose your own services to other accounts through ENI-based endpoints. For communication between your own workloads, [Amazon VPC Lattice](https://aws.amazon.com/vpc/lattice/) offers a higher-level abstraction that handles service discovery, IAM-based access control, and traffic management for HTTP, HTTPS, and gRPC services without requiring network-level coordination between teams. For private access to specific network resources, such as databases, on-premises endpoints, or third-party TCP services, [VPC Lattice VPC Resources](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html) extend the same service-network model to TCP resources.

Most organizations will use more than one of these services simultaneously. The goal is to use each where it provides the most value. For the recommended architecture combining these services, see [Building your connectivity stack](#building-your-connectivity-stack) at the end of this page.

## Policy-driven network management with AWS Cloud WAN

[AWS Cloud WAN](https://docs.aws.amazon.com/vpc/latest/cloudwan/what-is-cloudwan.html) lets you build, manage, and monitor your network through a single declarative policy. Rather than configuring individual Transit Gateways, peering connections, and route tables across Regions and accounts, AWS Cloud WAN centralizes your entire network topology into a JSON policy document. A network policy defines the entire topology: which Regions participate, how attachments are segmented and automatically connected into the network, and how traffic routes between segments. Changes to the policy are versioned and applied through a change set process, and the service takes care of building and updating the underlying infrastructure.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-file-code: **Policy-driven topology**

    ---

    Define your network as code. Segments, routing, attachment rules, and inter-Region connectivity are all declared in the network policy.

*   :material-chart-pie: **Segments**

    ---

    Logical isolation boundaries that control which VPCs can communicate. Traffic between segments requires explicit routing rules.

*   :material-tag-check: **Automated attachment acceptance**

    ---

    Attachments (VPC, Direct Connect, Site-to-Site VPN, Connect, or Transit Gateway route tables) connect to the correct segment automatically based on attachment metadata (tags, attachment type, AWS account membership, AWS Region) with or without manual approval.

*   :material-shield-check: **Service insertion**

    ---

    Route traffic between segments through Inspection VPCs by defining inspection rules in the policy.

*   :material-earth: **Multi-Region and single-Region**

    ---

    AWS Cloud WAN works for both global networks spanning many Regions and single-Region deployments where policy-driven management and segmentation are the primary value.

*   :material-routes: **Routing policies**

    ---

    Fine-grained control over route propagations, including route filtering, summarization, and BGP attribute manipulation for traffic engineering in multi-path environments.

*   :material-ip-network: **Dual-stack support**

    ---

    IPv4 and IPv6 routing configured in the same network policy.

*   :material-transit-connection-variant: **Transit Gateway integration**

    ---

    Existing Transit Gateways can peer with AWS Cloud WAN, enabling incremental adoption.

</div>

### AWS Cloud WAN Best Practices

#### Think of segments as routing domains, not environments

Design segments around trust boundaries and traffic flow, not around environment names. A common first instinct is to create "production" and "development" segments. That works, but it limits segmentation to a copy of your account structure. A segment is a routing domain: it decides which attachments learn which routes and where inspection and routing policy apply. You can still have a segment per environment, but start from the routing and security boundaries you actually need.

Some examples of segments built this way:

| Segment | What it groups | Why it is its own routing domain |
| --- | --- | --- |
| `pci` | VPCs handling cardholder data, across production and staging | Strict inspection on any traffic entering or leaving the segment, whatever the environment |
| `sharedservices` | DNS, monitoring, and identity services | Controlled access from many other segments without connecting those segments to each other |
| `hybrid` | Direct Connect, VPN, and Connect attachments to on-premises | Service insertion forces traffic to and from other segments through an Inspection VPC. Filtering, summarization, and path preference for on-premises live on the segment share or the hybrid attachments, apart from VPC-to-VPC routing |
| `external` | VPN or Connect tunnels to a third-party internet security provider | Internet-bound traffic is a different trust boundary from on-premises. Workload segments learn a default route toward the provider, and the provider only needs return routes for the VPCs it serves, not your on-premises routes |

Putting hybrid or external attachments in the same segment as your VPCs is the common shortcut, and it breaks as the network grows. Each connection can receive every VPC prefix, consuming its route allowance and leaving no single policy boundary where those advertisements can be reduced. In separate segments, segment shares and routing policies control which prefixes each hybrid or external connection receives. For a small network with few Regions, low route counts, and no boundary-specific policy, one segment is still reasonable; splitting costs more sharing configuration.

#### Automate attachment acceptance with AWS Organizations SCPs

AWS Cloud WAN attachment acceptance policies determine which attachments can connect to which segments, based on attachment's metadata, being the main one the use of tags. The key to making this work at scale without manual approval is controlling those tags at the source.

Use [AWS Organizations Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) (SCPs) to enforce tagging requirements on resources across your accounts. When accounts in a specific OU create VPCs with the required tags (for example, `segment:production` or `segment:sharedservices`), Cloud WAN automatically accepts the attachment into the correct segment. No tickets, no manual review by the networking team.

This combination of SCPs for tag governance and attachment policies for automated acceptance removes the networking team as a bottleneck for attachment onboarding while maintaining control over which traffic land in which segments.

#### Use service insertion for agile security enforcement

AWS Cloud WAN's service insertion capability lets you route intra or inter-segment traffic through Inspection VPCs running [AWS Network Firewall](https://aws.amazon.com/network-firewall/) or third-party appliances. The inspection rules are defined in the network policy, so changing which traffic gets inspected, or routing it through a different Inspection VPC, is a policy change rather than a manual routing update across multiple Transit Gateways. A network function group can also hold an [Amazon VPC SSE connect](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html) attachment, used with `send-to` only, which makes an SSE provider the network function; see [Partner SSE solutions](remote-access.md#partner-sse-solutions).

This matters because security and inspection requirements change. A new compliance requirement might mandate inspection of traffic between two segments that previously communicated directly, or you can also apply cost-optimization strategies by removing inspection in environments that are protected using other security mechanisms. With service insertion, that's a policy update applied across all affected Regions and segments.

#### Apply routing policies at network boundaries

Apply AWS Cloud WAN [routing policies](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html) where routes cross attachments, segment shares, or core network edges. At each boundary, define which routes can propagate, whether they should be summarized, and which path should be preferred. A hierarchical address plan complements the policy: contiguous per-Region blocks let one rule express the intent without maintaining a list of every VPC prefix.

| Goal | Policy pattern | Why it scales |
| --- | --- | --- |
| Limit routes advertised to on-premises | On each Region's VPN, Direct Connect, or Connect attachment, match the IPv4 and IPv6 regional blocks separately. Allow them before a catch-all drop when advertising individual prefixes, or summarize them when only the aggregates should be advertised | One rule per regional block and address family replaces a list of every VPC prefix and limits propagation to the intended boundary |
| Control propagation between segments | Filter routes on the segment share; share policies run after attachment policies. On VPC attachments, use inbound drop rules for secondary ranges such as `100.64.0.0/10` that must remain local | The share becomes one boundary for every attachment in both segments, while local or overlapping secondary ranges stay out of the core network |
| Control regional egress propagation | Filter which default routes cross attachment, segment-share, and core network edge boundaries; use service insertion, not routing policy, to steer traffic through inspection | Workload Regions learn only their intended egress defaults, while route propagation remains separate from the inspection path |
| Select a path across multiple hybrid connections | Set local preference, MED, or AS path on BGP-capable attachments | The policy expresses active/active or active/standby routing without a separate routing appliance |

!!! note "Take into account"

    * VPC attachments support only inbound allow and drop actions. You cannot tag VPC routes with a BGP community at ingress, summarize them, or change their BGP attributes; classify their origin with contiguous prefixes from the address plan instead.
    * BGP communities work on Site-to-Site VPN, Connect, and Direct Connect attachments. Transit Gateway route table attachments don't support BGP communities.
    * Community ASNs in a policy can't overlap the core network ASN range, and on-premises routers can't advertise communities that contain an ASN the core network uses ([ASN constraints](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-routing-policies.html#cloudwan-routing-policies-considerations-bgp-asn-constraints)).
    * Over Direct Connect, only standard communities reach Cloud WAN, and when two locations advertise the same prefix, only the best path's communities are kept ([restrictions](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-cloud-wan.html#bgp-community-support-cloudwan)).
    * Summarization works only outbound on BGP-capable attachments and resets MED, local preference, AS path, and communities. Plan path preference for the generated summary separately.
    * Allow and drop end evaluation; summarize and set actions don't. Order modifications before terminal actions, and aggregate by Region because each policy supports a limited number of rules.
    * Routing policies don't apply to network function groups; use service insertion for inspection. The routing-information API exposes learned and advertised routes and BGP attributes before policy is applied, so verify final advertisements from the receiving peer.

#### Plan IPv6 from the start

AWS Cloud WAN supports dual-stack routing. Configure IPv6 alongside IPv4 in your network policy from the beginning, even if not all workloads use IPv6 today. Retrofitting IPv6 into an existing network policy is more disruptive than including it from the start, and IPv6 adoption is accelerating across AWS services.

#### Treat the network policy as code

The AWS Cloud WAN console provides policy versioning and change sets, which is a good starting point. For production networks, go further: store the network policy document in a Git repository, use pull requests for proposed changes, and run validation before applying. AWS Cloud WAN will build the global network once changes are approved and applied, so the review process is your control gate.

Deploy the policy with infrastructure as code (IaC). However, the core network resource in any IaC framework creates and executes a policy version in one step, so it doesn't show the change set or a [Policy Dry Run](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-dry-run.html) before the change goes live. Add both reviews to a pipeline:

1. Create a policy version from the proposed document through the [Network Manager API](https://docs.aws.amazon.com/networkmanager/latest/APIReference/API_PutCoreNetworkPolicy.html), without executing it; the live network doesn't change. Run this from the core network owner's account, because accounts that share the core network through AWS RAM can't run Dry Run.
2. Read the version's change set (the Regions, segments, and attachment associations it changes), then run Dry Run to see which routes are added, removed, or updated in each segment and edge location.
3. Attach the change set and Dry Run results to the pull request. Stop for review on removed routes, blackhole routes, overlapping routes, and routes whose outcome Dry Run can't predict.
4. After approval, confirm the results aren't stale, apply the same document with your IaC tool, and compare the routes before and after with the [GetNetworkRoutes](https://docs.aws.amazon.com/networkmanager/latest/APIReference/API_GetNetworkRoutes.html) API.

Dry Run is advisory: it predicts routes, not whether security groups, network ACLs, or firewalls permit the traffic. Keep one policy change in flight, because a version going live makes the others out of date. Results also go [stale](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-dry-run.html#cloudwan-policy-dry-run-states) when attachments are created or deleted or change the routes they advertise. Those changes, and routing-policy label changes on attachments, don't go through a policy version, so no change set or Dry Run shows them: control them through attachment acceptance and IAM, and check their effect with the GetNetworkRoutes API.

Dry Run can't run on core networks with [unsupported configurations](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policy-dry-run.html#cloudwan-policy-dry-run-unsupported): 1:1 NAT, routing policies on edge location pairs, an associated Route 53 Global Resolver, or some attachment types. Test those changes on a non-production core network and roll them out in stages.

This approach gives you audit trails, peer review, rollback capability through version control, and the ability to test policy changes in a non-production network before applying to production. It also means your network topology is documented by definition, since the policy *is* the documentation.

#### Enable Cloud WAN Flow Logs from day one

Enable [Cloud WAN Flow Logs](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cwan-flow-logs.html) when you deploy the core network to get a central view of traffic across segments and Regions. Creating the first flow log moves the core network into an updating state, so it's easier at deployment than on a live network. Each flow is logged where it enters and where it leaves the core network, so filter on `flow-direction` before summing bytes. Tunnel-less Connect and Transit Gateway route table attachments aren't logged; their flows appear on the underlying VPC attachment or peering.

#### Scope Multipath Resilience to the Region pairs that need it

On Cloud WAN, [Multipath Resilience](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone) works per Region pair: covering a pair replicates all traffic between the Core Network Edges in those two Regions, whatever the segment or application, and adds a per-GB charge on data sent between them, on top of data processing and inter-Region data transfer ([Cloud WAN pricing](https://aws.amazon.com/cloud-wan/pricing/)). Cover a pair when its loss-sensitive traffic justifies paying for everything else between those Regions. When only a few workloads need it, leave the pair uncovered and use a [cross-Region VPC peering connection](#use-peering-for-specific-justified-connections-not-as-a-backbone) with Multipath Resilience between their VPCs.

Name the covered pairs explicitly. If you don't, coverage follows whichever of your edge locations are in supported Regions, so adding an edge location, or a Region gaining support, changes which traffic is replicated and charged without anyone deciding it. With explicit pairs, every change in coverage goes through a policy version you review. For the syntax, see [Enable multipath resilience in a core network policy](https://docs.aws.amazon.com/network-manager/latest/cloudwan/enable-multipath-resilience-cloudwan.html); the [AWS Cloud WAN blueprints](https://github.com/aws-samples/aws-cloud-wan-blueprints/blob/main/policy/1-core_network_version_configuration.md#multipath-resilience) show it in a complete core network policy.

Replication starts and ends at the Core Network Edges, and AWS documents it for VPC-to-VPC traffic between Regions. The path from on premises, over Site-to-Site VPN, Connect, or Direct Connect, is outside the [SLA](https://aws.amazon.com/vpc/features/vpc-multipath-resilience/sla/), so design it for [resilience on its own](hybrid-multicloud.md#design-resiliency-across-locations-and-devices).

### When to use AWS Cloud WAN

AWS Cloud WAN is a natural fit when building a new multi-account network in AWS. The network policy defines your entire topology declaratively, so you avoid the operational overhead of stitching together individual Transit Gateways and peering connections as you grow. This applies whether you're starting in one Region or many.

For existing environments with Transit Gateways, consider moving to AWS Cloud WAN when:

* You need centralized segmentation policies that apply consistently across your network, and managing individual Transit Gateway route tables has become error-prone.
* Your organization is scaling to dozens or hundreds of accounts and manual route management is slowing teams down.
* You want policy-driven attachment acceptance to remove the networking team as a bottleneck for attachment onboarding.
* You operate Transit Gateways in multiple Regions and managing inter-Region routing has become complex.

#### Migrating from Transit Gateway

AWS Cloud WAN integrates directly with existing Transit Gateway deployments through Transit Gateway peering attachments. This enables incremental migration:

1. Create your AWS Cloud WAN core network alongside existing Transit Gateways.
2. Peer Transit Gateways to AWS Cloud WAN as core network attachments. Over the peering attachment, you can create segmentation by extending Transit Gateway route tables to segments using TGW route table attachments.
3. If your network requires inspection, connect an inspection VPC to AWS Cloud WAN, pointing to the same firewall solution. Once the Service Insertion rules are applied, *local Transit Gateway traffic* stays in the existing inspection VPC or [network function attachment](#attach-inspection-using-a-network-function-attachment), while other traffic goes through the new inspection VPC. If the Transit Gateway uses a Network Firewall network function attachment, this requires a new firewall with the same configuration.
4. Gradually move VPC attachments from Transit Gateway to AWS Cloud WAN. You can create the core network attachment, shift traffic to the new core network attachment, and remove the Transit Gateway attachment when you validate the traffic. If an attachment uses [Transit Gateway 1:1 NAT](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-nat.html), recreate its rules as [Cloud WAN 1:1 NAT](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-nat.html) rules before shifting traffic. Cloud WAN does not support NAT on transit gateway route table attachments.
5. Decommission Transit Gateways as they become empty.

This approach avoids a disruptive one-step migration and lets you validate the new network behavior with non-critical workloads first. There is no urgency to migrate from a working Transit Gateway setup. AWS Cloud WAN peers with existing Transit Gateways, so you can adopt it at your own pace.

!!! note "Multipath Resilience during the migration"

    A Transit Gateway peering with Cloud WAN is in a single Region, and Multipath Resilience applies only to [inter-Region peering attachments](https://docs.aws.amazon.com/vpc/latest/tgw/enable-multipath-resilience-tgw.html), so that peering doesn't support it. AWS documents replication on Cloud WAN for VPC-to-VPC traffic between Regions and doesn't say whether flows that enter the core network through a peering get it. As a precaution, keep loss-sensitive flows on the Transit Gateway inter-Region peering with Multipath Resilience until the VPCs at both ends move to Cloud WAN in the same wave, and cover that Region pair in the core network policy before the wave starts.

### Combining AWS Cloud WAN with other Networking services

| Combination | AWS Cloud WAN handles | Other service handles |
| --- | --- | --- |
| **AWS Cloud WAN + VPC Lattice** | Network backbone and segmentation | Service-to-service (HTTP/HTTPS/gRPC) communication with IAM-based auth policies |
| **AWS Cloud WAN + VPC Resources** | Network backbone and segmentation | Private TCP access to specific resources (databases, on-prem endpoints) without requiring network-level routing between consumer and provider VPCs |
| **AWS Cloud WAN + PrivateLink** | Inter-VPC routing | Private access to AWS services (gateway/interface endpoints) |
| **AWS Cloud WAN + Transit Gateway** | Global policy-driven network (during migration, both run side by side) | Regional hub-and-spoke routing for VPCs not yet migrated |
| **AWS Cloud WAN + VPC Peering** | Primary network backbone | Direct low-latency, high-throughput connectivity for specific VPC pairs (for example, database replication) |
| **AWS Cloud WAN + Route 53 Global Resolver** | Private path and segments that act as DNS access sources | DNS resolution for hybrid and branch clients; see [DNS Architecture](../foundation/dns.md#global-resolver-for-clients-outside-vpcs) |

!!! note "Global Resolver needs policy version 2026.10"

    Closest-Region routing for Global Resolver needs core network [policy version](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policies-json.html#cloudwan-version-json) 2026.10 or later. That version breaks ties between equivalent cross-Region routes with a default MED, so without a routing preference, traffic to those destinations can shift Region once when the update takes effect. Set the preference with an edge location routing policy before you update. Dry Run supports neither that routing policy nor an associated Global Resolver, so test the update on a non-production core network first.

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS Cloud WAN documentation**

    ---

    Complete service documentation including network policy, segments, attachments, service insertion, routing policies, and pricing.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/cloudwan/what-is-cloudwan.html)

*   :material-file-document-multiple: **Amazon VPC SSE connect documentation**

    ---

    How SSE connect peers with your provider, account linking, routing, monitoring, and quotas, with the Transit Gateway and Cloud WAN attachment pages.

    [:octicons-arrow-right-24: User Guide](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) / [Attachments and routing](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-attachments-routing.html) / [Transit Gateway attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-sse-connect.html) / [Cloud WAN attachments](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html)

*   :material-github: **AWS Cloud WAN blueprints**

    ---

    Reference architectures and IaC templates for common AWS Cloud WAN deployment patterns.

    [:octicons-arrow-right-24: GitHub repository](https://github.com/aws-samples/aws-cloud-wan-blueprints)

*   :material-school: **AWS Cloud WAN workshop**

    ---

    Hands-on workshop to build and configure an AWS Cloud WAN network.

    [:octicons-arrow-right-24: Workshop](https://catalog.workshops.aws/cloudwan/en-US)

*   :material-post: **AWS Cloud WAN blog posts**

    ---

    Architecture walkthroughs, feature announcements, and implementation guides from the AWS Networking & Content Delivery blog.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-cloud-wan/)

*   :material-domain: **Customer success stories**

    ---

    How organizations use AWS Cloud WAN to simplify and scale their global networks.

    [:octicons-arrow-right-24: Case studies](https://aws.amazon.com/solutions/case-studies/browse-customer-success-stories/?ams%23interactive-card-vertical%23pattern-data-524264962.search=Cloud%20WAN)

*   :material-file-document: **Multipath Resilience for AWS Cloud WAN**

    ---

    The `multipath-resilience` block in the core network policy, edge sets, and how to view coverage per policy version.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/network-manager/latest/cloudwan/enable-multipath-resilience-cloudwan.html)

</div>

## Application-layer service communication with Amazon VPC Lattice

[Amazon VPC Lattice](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html) operates at the application layer, handling service-to-service communication without requiring you to manage the underlying network plumbing. VPC Lattice abstracts away VPC boundaries, letting services communicate across VPCs and accounts through a managed application networking layer. It operates independently of your network topology.

This section focuses on VPC Lattice **services**: the HTTP, HTTPS, and gRPC workloads your teams build and expose to each other. For private access to network resources such as databases, on-premises endpoints, or third-party TCP services, see the [VPC Resources](#private-resource-access-with-vpc-lattice-vpc-resources) section that follows. Both capabilities are part of VPC Lattice and share the same service network construct, which lets you combine them when needed.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-swap-horizontal: **Service networks**

    ---

    Logical groupings that enable communication between associated services and VPCs. Applications within a service network can discover and communicate with each other.

*   :material-shield-lock: **IAM auth policies**

    ---

    Identity-based access control at the service level. Define which principals (IAM roles, accounts, organizations) can invoke which services, regardless of network topology.

*   :material-scale-balance: **Traffic management**

    ---

    Weighted routing across target groups for canary deployments, blue/green releases, and gradual migrations across compute types (EC2, ECS, EKS, Lambda, ALB).

*   :material-account-multiple: **Cross-account sharing**

    ---

    Share VPC Lattice service networks or services via AWS RAM with specific accounts or your entire organization. No CIDR coordination required between accounts.

*   :material-protocol: **HTTP, HTTPS, and gRPC**

    ---

    Listeners for HTTP, HTTPS, and gRPC services. Services define their protocol, port, and routing rules; VPC Lattice handles the connectivity. For TCP-only workloads like databases, use [VPC Resources](#private-resource-access-with-vpc-lattice-vpc-resources) instead.

*   :material-ip-network: **Dual-stack support**

    ---

    IPv4, IPv6, and dual-stack configurations for services and target groups.

</div>

### How VPC Lattice complements network connectivity

VPC Lattice does not replace AWS Cloud WAN or Transit Gateway. It operates at a different layer. Your network connectivity handles IP-level routing between VPCs. VPC Lattice handles application-level service communication in parallel of whatever network connectivity exists, or even without it.

With VPC Lattice, services in different VPCs can communicate without any network-level connectivity between those VPCs. VPC Lattice manages the data plane transparently. This means you can decouple your service communication architecture from your network topology.

### VPC Lattice Best Practices

#### Associate each consumer VPC with a single service network

A VPC can associate with one service network at a time through a service network VPC association, which places the VPC Lattice data plane directly inside the consumer VPC. This is the recommended consumption model for VPCs: a single, well-known entry point for everything that VPC consumes over VPC Lattice.

The alternative, using a service network VPC endpoint to reach additional service networks from the same VPC, fragments the consumption model. Different services in the same VPC end up reaching VPC Lattice through different constructs, which makes access logs harder to correlate, security group and auth policy reasoning more complex, and troubleshooting slower. The single-association model keeps every VPC Lattice-bound request from that VPC flowing through one place, which simplifies observability (one coherent set of access logs), auth policy attribution (one service network policy applies), and day-2 operations.

Keep this as the default unless you have a specific reason to deviate. Legitimate exceptions exist, for example a shared tooling VPC that needs short-term access to a service network it doesn't usually consume. Treat those as exceptions, not the pattern.

#### Size service networks around business domains, not environments or consumers

Because the recommendation is that consumer VPCs associate with a single service network, the way you carve up service networks directly shapes what each consumer sees. Group related capabilities into service networks aligned with **business domains** (for example, `payments`, `inventory`, `identity`), not environment names like `production` or `staging` and not infrastructure boundaries like accounts or VPCs.

A key piece of flexibility: a VPC Lattice **service or resource configuration can be associated with more than one service network**. You don't have to duplicate a service to expose it to different consumer groups, and you don't have to collapse unrelated domains into one service network just because some consumers need both. Publish each service or resource once, then associate it with whichever service networks represent the consumer groups that should reach it.

Two anti-patterns to avoid:

* **A single organization-wide service network for everything**. Every service and resource ends up behind one auth policy, one set of access logs, and one failure domain. Ownership blurs and misconfigurations have a broad blast radius.
* **One service network per consumer VPC or per consuming application**. This inverts the association model. If every provider publishes a dedicated service network per consumer, consumers cannot reach multiple providers at once. The exception is when the service network lives in the **consumer's own account**, aggregating resources shared to them from multiple providers behind a single association the consumer owns.

#### Enable auth policies from day one

VPC Lattice auth policies provide IAM-based access control at the service level. Instead of managing security groups and NACLs to control which VPCs can talk to which, you define policies that specify which principals (IAM roles, accounts, organizations) can invoke which services, regardless of where they run.

The full zero-trust posture requires consumer applications to sign requests with AWS SigV4 (or SigV4A), which takes time to roll out across existing codebases. You don't need to wait. Auth policies support conditions on request attributes (source VPC, HTTP method, path, headers) alongside principal identity, so you can enable a policy on day one using what the request already carries, then tighten to principal-based conditions as consumers adopt signing. This gives you access logs, explicit allow/deny decisions, and a working control plane immediately, without blocking on application changes.

Retrofitting auth policies onto services deployed with no policy at all is harder than starting with a permissive one. Consumers may already rely on open access, and adding restrictions later requires coordinating with every consuming team.

#### Use weighted routing for safe deployments

VPC Lattice services support weighted routing to target groups, which lets you shift traffic gradually between versions of a service or between compute types. This is useful for:

* Canary deployments: send 5% of traffic to a new version, monitor, then increase.
* Compute migrations: gradually shift traffic from EC2 to ECS or Lambda without a one-step switch.
* In-place upgrades: run old and new versions side by side, shifting traffic as confidence grows.

Weighted routing works across target types, so you can route to a mix of EC2 instances, ECS tasks, EKS pods, and Lambda functions within the same service.

#### Design service networks for multi-account from the start

Share service networks via AWS RAM at the organizational unit level, not individual accounts. This scales automatically as new accounts are added to the OU. Service owners maintain control over their services and auth policies; consuming accounts associate their VPCs with the shared service network.

This model enables platform teams to create shared service networks that application teams across the organization can consume without network-level coordination.

#### Keep each Region a cell and treat cross-Region access as an exception

An Amazon VPC Lattice service network is a Regional construct, so a client in one Region can't associate its VPC with a service network in another Region. Design each Region as a cell: replicate the service network, its resource gateways, and its auth policies in every Region that hosts consumers or providers, and associate each VPC with the service network in its own Region. A Regional service network keeps the failure domain, the auth policy, and the access logs inside one Region, and cross-Region dependencies stay visible instead of hidden in the data path.

Route clients to the right Region with Amazon Route 53 latency or failover records and, where the recovery objective requires it, Amazon Application Recovery Controller. Keep cross-Region calls out of the steady-state path of an active-active design, so that a Region can serve its own consumers when another Region is impaired. An interface endpoint fails over between Availability Zones, not between Regions, so Region failover has to be built in DNS.

When a client in one Region must reach a service in another Region, treat it as a documented exception. Two patterns fit:

| Pattern | How it works | Choose it when |
| --- | --- | --- |
| **Cross-Region PrivateLink as a VPC resource** | The provider publishes the service as a PrivateLink endpoint service with [cross-Region access](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html#endpoint-service-cross-region), behind a Network Load Balancer that targets the service itself. The consumer creates a cross-Region interface endpoint in its own Region and brings it into that Region's service network as a VPC resource defined by the endpoint's DNS name, with custom names in Route 53 private hosted zones and Profiles, as in the [VPC Lattice enterprise networks blog post](https://aws.amazon.com/blogs/networking-and-content-delivery/amazon-vpc-vattice-modernize-and-simplify-your-enterprise-network-architectures/) | You have no routed backbone between the Regions, or CIDRs overlap, which this pattern supports. The service network auth policy doesn't apply to resource configurations, so access control rests on the endpoint service's allowed principals and on security groups |
| **Service network endpoint over an existing backbone** | Reach a service network endpoint in the provider Region over AWS Cloud WAN or Transit Gateway peering, and resolve the service by custom domain name with a private hosted zone per Region | You already operate a routed backbone and the CIDRs don't overlap. Service network auth policies still apply to VPC Lattice services on this path |

Avoid these shortcuts, because each one hides a dependency:

* **NLB IP targets that point at AWS-managed endpoint addresses.** Don't use the addresses of service network endpoints or other AWS-managed endpoint network interfaces as Network Load Balancer IP targets. The [VPC Lattice resource configuration documentation](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html) doesn't describe those addresses as stable, so the path can break when those addresses change. Use the DNS name through a resource configuration. This departs from the cross-Region example in the VPC Lattice enterprise networks blog post, which fronts a service network endpoint with a Network Load Balancer.
* **PrivateLink plus an NLB as the default between every pair of Regions and environments.** It adds a hop and spreads endpoints everywhere. Keep it for the few services that need it.
* **An untested Region boundary.** Test SigV4 signing, auth policies, DNS failover, and latency-based routing across the Region boundary before you standardize the pattern. Each of these behaves per Region, so a client that signs for one Region, an auth policy that lives in another, or a private hosted zone that exists in only one can each fail in ways that a single-Region test never shows.

Cloud WAN or Transit Gateway routing for HTTP traffic without VPC Lattice across Regions is simpler, but it gives up identity-based auth policies on that path. So does cross-Region PrivateLink as a VPC resource, because the [service network auth policy doesn't apply to resource configurations](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html). Proxy fleets for consumers that can't reach a service network endpoint directly are largely superseded by service network endpoints, as the [External Connectivity to Amazon VPC Lattice blog post](https://aws.amazon.com/blogs/networking-and-content-delivery/external-connectivity-to-amazon-vpc-lattice/) notes. For the PrivateLink side of cross-Region access, see the [AWS PrivateLink documentation on cross-Region access](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html#endpoint-service-cross-region).

Cost depends on the pattern. Cross-Region PrivateLink as a VPC resource adds the interface endpoint's hourly and per-GB charges, inter-Region data transfer that the endpoint owner pays in both directions, an hourly charge to the provider for each remote Region with an active endpoint, and the hourly and per-GB charges for the VPC resource in the consumer's service network. A service network endpoint over a backbone adds inter-Region data transfer and the backbone's data processing. Replicating the service network adds the hourly charge of each VPC Lattice service and VPC resource in every Region that you replicate into, so replicate only where consumers or providers live. See [VPC Lattice pricing](https://aws.amazon.com/vpc/lattice/pricing/) and [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/).

***Key insight:*** *A VPC Lattice service network is Regional. Replicate it per Region, keep cross-Region calls out of the steady state, and treat each cross-Region path as a tested, documented exception.*

#### Enable access logs for visibility

Configure access logging to S3, CloudWatch Logs, or Kinesis Data Firehose on your service networks. Access logs capture every request flowing through VPC Lattice, including source and destination identities, latency, response codes, and auth policy decisions. This visibility is essential for troubleshooting, security auditing, and understanding service-to-service traffic patterns.

#### Plan IPv6 from the start

VPC Lattice supports IPv4, IPv6, and dual-stack configurations. Configure based on your service requirements, but include IPv6 from the beginning to avoid retrofitting later.

### When to use Amazon VPC Lattice

VPC Lattice is well suited for any new service-to-service communication pattern over HTTP, HTTPS, or gRPC, regardless of whether you're building a new environment or adding services to an existing network. Because it operates independently of your network topology, adopting VPC Lattice doesn't require changes to your existing IP-based network setup.

Consider VPC Lattice for services when:

* Application teams need to expose or consume HTTP/HTTPS/gRPC services across VPC and account boundaries without filing network change requests.
* You want identity-based access control (IAM auth policies) for service communication instead of managing security groups and NACLs per connection.
* You're running mixed compute (EC2, ECS, EKS, Lambda) and need a unified way to route traffic across target types.
* You want built-in traffic management (weighted routing, health checks) without deploying additional load balancers.

For TCP-only workloads (databases, message brokers, legacy protocols, on-premises resources), use [VPC Resources](#private-resource-access-with-vpc-lattice-vpc-resources) instead. Both capabilities can live in the same service network.

#### Onboarding services from existing connectivity patterns

If your services currently communicate through PrivateLink endpoint services, internal load balancers, or direct IP-based connectivity, you can onboard them to VPC Lattice incrementally without disrupting existing traffic.

**From PrivateLink endpoint services**: Create the service in VPC Lattice with the same backend targets (or point to the existing NLB as IP target group). Update consumers to use the VPC Lattice service DNS name instead of the PrivateLink endpoint DNS. You can run both in parallel during the transition. Once all consumers have migrated, decommission the PrivateLink endpoint service.

**From IP-routable connectivity (internal ALBs/NLBs or direct IPs over AWS Cloud WAN / Transit Gateway / VPC Peering)**: Services reached today through a routable IP path, whether fronted by an internal ALB/NLB or accessed directly by instance IP, can move to VPC Lattice without changing the underlying network connectivity. Register the existing target as a VPC Lattice target group: an internal ALB as an ALB target, an internal NLB as an IP target group, or the compute itself (EC2, ECS, EKS, Lambda) as a native target. Consumers switch from the existing DNS name or IP address to the VPC Lattice service DNS name. The current IP-based network can stay in place for other traffic, and over time you can migrate from load-balancer-backed targets to compute-native targets to drop the load balancer entirely. In exchange, you gain VPC Lattice auth policies, access logs, and cross-account sharing on top of whatever backend you started with.

In all cases, VPC Lattice's weighted routing makes the transition safer. You can shift a small percentage of traffic to the VPC Lattice path, validate behavior, and gradually increase until the migration is complete.

### Combining VPC Lattice with other Networking services

| Combination | VPC Lattice handles | Other service handles |
| --- | --- | --- |
| **VPC Lattice + VPC Resources** | Service-to-service communication (HTTP/HTTPS/gRPC) with auth policies and traffic management | Private TCP access to resources (databases, on-prem endpoints) sharing the same service network |
| **VPC Lattice + AWS Cloud WAN** | Service discovery, auth policies, and traffic management at the application layer | Network backbone, segmentation, and global routing |
| **VPC Lattice + Transit Gateway** | Application-layer features (auth, weighted routing, access logs) for service communication | IP-level routing between VPCs |
| **VPC Lattice + Interface VPC endpoint** | Service-to-service communication between your own workloads and 3rd-parties | Private access to AWS services and 3rd-parties (if not yet onboarded to VPC Lattice) |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **Amazon VPC Lattice documentation**

    ---

    Complete service documentation including service networks, auth policies, target groups, listeners, and access logs.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html)

*   :material-github: **Amazon VPC Lattice blueprints**

    ---

    Reference architectures and IaC templates for common VPC Lattice deployment patterns.

    [:octicons-arrow-right-24: GitHub repository](https://github.com/aws-samples/amazon-vpc-lattice-blueprints)

*   :material-school: **Amazon VPC Lattice workshop**

    ---

    Hands-on workshop to build and configure VPC Lattice service networks.

    [:octicons-arrow-right-24: Workshop](https://catalog.workshops.aws/vpc-lattice/en-US)

*   :material-post: **Amazon VPC Lattice blog posts**

    ---

    Architecture patterns, feature announcements, and implementation guides from the AWS Networking & Content Delivery blog.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/amazon-vpc-lattice/)

*   :material-domain: **Customer success stories**

    ---

    How organizations use VPC Lattice to simplify service-to-service connectivity.

    [:octicons-arrow-right-24: Case studies](https://aws.amazon.com/solutions/case-studies/browse-customer-success-stories/?ams%23interactive-card-vertical%23pattern-data-524264962.search=VPC%20Lattice)

</div>

## Private resource access with VPC Lattice VPC Resources

[VPC Lattice VPC Resources](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html) extend VPC Lattice to network-level resources. Where VPC Lattice services handle HTTP, HTTPS, and gRPC workloads you build and expose, VPC Resources give you a scalable way to expose TCP resources (databases, on-premises endpoints, third-party services reachable by IP or DNS name) for private consumption across VPCs and accounts. Consumers reach those resources through a resource gateway in the provider VPC without requiring VPC peering, Transit Gateway or AWS Cloud WAN attachments, or non-overlapping CIDRs between consumer and provider networks.

VPC Resources address a common pain point: exposing a managed database, a legacy on-premises system, or a third-party SaaS endpoint to multiple consumer VPCs and accounts has historically required either a PrivateLink endpoint service (with an NLB in front of the resource) or full network-level routing through Transit Gateway or peering. Resource configurations collapse that into a single construct that can be shared through AWS RAM alongside your VPC Lattice services.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-database-lock: **Resource configurations**

    ---

    Represent a resource (or group of resources) by IP address, domain name, ARN (for example, an RDS DB instance), or a range of addresses by CIDR. For single resources and groups, consumers can connect by the custom domain name you assign rather than the actual IP. A CIDR range is different: no custom domain name, and consumers reach it through a tunnel endpoint using GENEVE encapsulation rather than a DNS name.

*   :material-gate: **Resource gateway**

    ---

    An ENI-based ingress point in the provider VPC, spanning multiple Availability Zones. All consumer traffic lands on the resource gateway and is forwarded to the backend resource as if it were local traffic. Acts as the boundary where VPC Lattice hands traffic off to your VPC.

*   :material-account-multiple: **Service network or direct access**

    ---

    Associate resource configurations with a service network (the recommended pattern at scale) or expose them through a standalone resource VPC endpoint for direct, per-consumer access without a service network.

*   :material-share-variant: **Cross-account sharing via RAM**

    ---

    Resource configurations and service networks are shared through AWS Resource Access Manager, so provider teams control what they publish and consumer teams associate their VPCs on their own timeline. No CIDR coordination required.

*   :material-arrow-right-bold: **Unidirectional TCP access**

    ---

    Consumers initiate connections to the resource and receive responses on the same connection; the provider cannot initiate new connections back to consumer VPCs.

*   :material-swap-horizontal: **Overlapping CIDRs supported**

    ---

    Because traffic is NATed through the resource gateway's IPs, consumer and provider VPCs can have overlapping CIDR blocks. This applies to single, group, and ARN configurations; it does not extend to CIDR-range configurations, where the consumer addresses hosts by their real provider-side IPs inside the tunnel.

*   :material-lan-connect: **Works with on-premises and third parties**

    ---

    A resource configuration can point to an IP address or DNS name reachable from the provider VPC, including on-premises resources accessible via Direct Connect or VPN, and third-party SaaS endpoints.

*   :material-ip-network: **Dual-stack support**

    ---

    Resource gateways support IPv4, IPv6, or dual-stack addressing, so consumers can reach resources over whichever IP family their workload uses.

</div>

### How VPC Resources complement network connectivity

Like VPC Lattice services, VPC Resources operate independently of your network topology. Your network connectivity handles IP-level routing between VPCs for general traffic. VPC Resources handle targeted, private access to specific resources on top of whatever network connectivity exists, or without any network-level connectivity at all.

This is particularly valuable in two common situations:

* **Overlapping CIDRs**: Consumer and provider VPCs can have the same CIDR block. The resource gateway NATs traffic so consumers never see provider-side IPs. This holds for single, group, and ARN configurations; CIDR-range configurations do not NAT, so overlapping address space between consumer and provider needs per-host routes on the consumer side and is best avoided.
* **Least-privilege exposure**: Expose a specific resource or a bounded set of addresses, not two entire networks. A resource configuration is an explicit, scoped entry point, easier to reason about than a route table joining whole VPCs. Scope it to a single resource (one IP, DNS name, or ARN) for the tightest exposure, or to a CIDR range when consumers need several hosts in one segment — still scoped and unidirectional, not the full reachability of Transit Gateway, Cloud WAN, or VPC peering.

VPC Resources are Regional like the service network they join, and a VPC can associate only with a service network in its own Region. A consumer in another Region reaches them through one of the patterns in [Keep each Region a cell and treat cross-Region access as an exception](#keep-each-region-a-cell-and-treat-cross-region-access-as-an-exception).

### VPC Resources Best Practices

#### Prefer service network association for scale

You can expose a resource configuration through a standalone resource VPC endpoint (per consumer) or by associating it with a service network. Beyond a handful of consumer VPCs, use the service network: each consumer associates its VPC once and reaches every resource and service the provider publishes there, and providers add or remove resources without consumers changing their endpoints.

Put a domain's databases and other TCP resources in the same service network as its VPC Lattice services, not in a separate "resources only" one. The service network is the unit of sharing and auth, so consumers get one association and one auth policy per domain (see [Typical pattern: a business domain exposes both](#typical-pattern-a-business-domain-exposes-both)).

Use standalone resource endpoints for targeted, short-lived, or strictly limited consumer scenarios, for example, granting a single application VPC temporary access to a specific resource without making it part of a broader service network.

!!! info "This recommendation covers single, group, and ARN configurations"
    CIDR-range configurations cannot join a service network. Each consumer VPC reaches them through its own tunnel endpoint, so the service-network scale-out pattern does not apply, and the choice between standalone endpoint and service network does not arise.

#### Decide who owns resource gateways in shared VPCs

In a VPC shared through AWS RAM, the VPC owner or a participant account that a subnet is shared with can create a [resource gateway](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html#resource-gateway-considerations) in a shared subnet. A participant-owned gateway lets an application team publish its own resources, but it changes what each side can reach and see:

* **Targets are limited to the participant's subnets.** IP address and CIDR targets must be inside the subnets shared with the participant, and each CIDR block must fit within a single subnet. On-premises ranges, peered VPCs, and subnets not shared with the participant are rejected. Domain-name targets are not subject to that range check, so a domain name is the way for a participant gateway to reach a resource outside its subnets, such as a database the VPC owner runs, as long as routing allows the connection. An Amazon RDS target specified by ARN must be in the gateway owner's account.
* **Ownership stays with the gateway owner.** Only the account that owns the resource gateway can create resource configurations on it, and the participant must attach its own security groups (not the VPC default security group or security groups shared with it).
* **The VPC owner carries the quota but has no visibility.** The VPC owner cannot view or modify participant-owned gateways or their resource configurations, yet the per-VPC resource gateway quota counts every gateway in the VPC, including participant-owned ones, and only the VPC owner can request an increase. A central networking team that owns shared VPCs should track gateway usage per VPC.
* **Metrics follow the gateway owner.** Resource gateway metrics go to the participant account, so include it in [centralized monitoring](../observability/service-monitoring.md#deploy-a-centralized-monitoring-account).

#### Size the resource gateway for your connection volume

The resource gateway NATs consumer traffic to the backend resource, so its IPv4 connection capacity is a design input. Each IPv4 address on a gateway ENI supports a limited number of simultaneous connections per destination IP, which makes the constraining dimensions the [IPv4 addresses per ENI](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html#ipv4-address-type-per-eni), the number of Availability Zones the gateway spans, and the number of destination IPs behind each resource configuration. For high-concurrency workloads (busy databases, long-lived TCP sessions), size the IPv4 addresses per ENI against the peak concurrent connections to each backend IP, and deploy the gateway across as many Availability Zones as the resource supports.

Plan this up front rather than discovering it under load, because the IPv4 addresses per ENI and the Availability Zones are both set at creation. A gateway that turns out too small is replaced, not resized: you create a new gateway with the settings you need, recreate the resource configurations on it, and associate them again wherever consumers reach them, which consumers see as a migration. Alarm on `PortAllocationErrors`, which counts connections the gateway could not establish because it ran out of source ports.

#### Place consumer endpoints in the Availability Zones the resource gateway covers

At least one Availability Zone of each consumer endpoint must overlap with the [resource gateway's](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html#resource-gateway-considerations), and an endpoint gets no address for the gateway's resource configurations in an Availability Zone the gateway does not span. Place endpoint subnets in the Availability Zones the gateway covers, and compare Availability Zone IDs rather than names across accounts, because the same name can map to a different physical Availability Zone in another account.

**Service-network endpoints.** A [service-network endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-service-networks.html) uses one subnet per Availability Zone. Each subnet needs a contiguous, unoccupied `/28` block for VPC Lattice services, reserved when the endpoint is created even if the service network has no services yet, and the free addresses each subnet needs grow with the number of resource configurations in the service network. Subnets can be added to an existing endpoint but not removed, so a wrong subnet means deleting and recreating the endpoint. A subnet added in an Availability Zone that the resource gateway does not span is accepted, but the endpoint gets no address there for that gateway's resource configurations.

**Tunnel endpoints.** A CIDR-range configuration is reached through a tunnel endpoint, a separate billable endpoint (charged per hour and per GB on top of resource gateway processing) with its own placement rules. An Availability Zone mismatch with the resource gateway is a common cause of failed creation.

#### Use custom domain names for stable consumer contracts

Give each resource configuration a custom domain name from a namespace the provider owns (for example, `payments-db.internal.example.com`). Consumers connect by name rather than by IP or ARN, so the provider can fail over, migrate, or upgrade the backing resource without consumers changing anything. VPC Lattice can manage a private hosted zone in the consumer VPC so the name resolves locally. By default, it does this only for domains the provider has verified, so providers should verify the custom domain names they publish. CIDR-range configurations have no custom domain name.

* **Choose the name once.** A resource configuration has one custom domain name, and it can't be changed. If two connections in the same VPC claim the same name, the first keeps the DNS record. The second fails for that resource until it is recreated, even after the first is deleted. The same happens when one VPC reaches a configuration through both a resource endpoint and a service-network endpoint. Endpoints report the conflict, but a service network VPC association doesn't, so resolve the name from an instance in the VPC to check.
* **Exclude domains the consumer already hosts.** If the consumer has a private hosted zone for the same domain associated with the VPC, VPC Lattice reports `PrivateDnsAlreadyExists` and leaves that zone unchanged. Exclude the domain from private DNS. Then, in the consumer's zone, point each custom domain name at the endpoint-specific domain name that VPC Lattice generates.
* **Keep private DNS narrow.** A managed zone answers for every name under its domain, so a zone for a broad parent domain stops other names under it from resolving. Keep the default of managing zones only for verified domains. For a group configuration with specified domains, include a wildcard for the group domain, or VPC Lattice creates no records for the group.
* **Treat private DNS changes as a reconnect.** Changes to private DNS settings apply only to resource configurations connected afterward. Configurations that are already connected keep their old behavior until they are reconnected, which interrupts them. An endpoint for a single resource configuration has to be recreated. Before turning private DNS on later, enable the VPC's DNS hostnames and DNS resolution attributes. The update doesn't check them, so names stay unresolvable until both are on.

#### Reach private MCP servers and internal APIs from Amazon Bedrock AgentCore Gateway

Amazon Bedrock AgentCore Gateway reaches private Model Context Protocol (MCP) servers and internal REST APIs through VPC Lattice when you configure a `privateEndpoint` on the gateway target. Traffic stays private through a resource gateway and resource configuration. For a backend in the gateway's account, or in another account that shares its resource configuration through AWS RAM, you don't need VPC peering, AWS Transit Gateway, or a public proxy. Private MCP is a supported pattern. See [VPC egress for Gateway targets](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-vpc-egress.html) and [Connect to private resources in your VPC using VPC Lattice](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/vpc-egress-private-endpoints.html).

Choose the mode by who must own the VPC Lattice resources and where the backend lives:

| Dimension | Managed VPC resources | Self-managed Lattice resources |
| --- | --- | --- |
| **What you provide** | VPC, subnets, and optional security groups. AgentCore creates the resource gateway and resource configuration | You create the resource gateway and resource configuration and pass the resource configuration ID to the target |
| **Cross-account backends** | Not supported. Use VPC peering, Transit Gateway, or AWS Cloud WAN | Supported by sharing the resource configuration through AWS RAM |
| **Visibility and revocation** | The only resource in your account is a read-only resource gateway that you can't configure | You see which backends are connected, who has access, and you can revoke each backend separately |
| **Permissions** | Amazon EC2 permissions and the AgentCore service-linked role. No VPC Lattice IAM permissions or SCP changes | VPC Lattice IAM permissions to create resource gateways, resource configurations, and service network associations, which can need SCP changes where your organization restricts VPC Lattice |
| **Choose it when** | The gateway and the backend are in the same account and you want the simplest setup | The backend is in another account, which is the usual case in a multi-account environment, or you need visibility, per-backend revocation, or shared resource configurations |

Several design decisions apply in both modes:

* **Use a routing domain to consolidate.** A `routingDomain` routes traffic through an intermediate VPC endpoint or internal load balancer while the request keeps the backend's real domain as the TLS server name. Use it to put several backends behind one entry point, such as a private API Gateway through its VPC endpoint, so that you operate fewer resource configurations.
* **Plan certificate trust.** By default the gateway trusts only certificates from public certificate authorities. For a private certificate authority, register the CA certificate on the target so that the gateway trusts it directly. Front the server with an internal Application Load Balancer that uses a public ACM certificate only when you can't do that. Monitor the expiry of the CA certificates that you register.
* **Keep identity providers private too.** If the OAuth identity provider runs in your VPC, use the private identity provider support so that token traffic doesn't leave the private path.
* **Scope security groups to the backend port.** Always pass a dedicated security group for the resource gateway. In managed mode, a target without one gets the VPC's default security group. Allow only the port that the backend listens on, usually TCP 443. The resource gateway is a network entry point into the VPC, so a broad rule extends reach beyond the one backend.
* **Plan addresses and Availability Zones.** The resource gateway consumes an IP address in each subnet that you specify, so reserve space for it. In self-managed mode, the resource gateway's port range and IP addresses also cap concurrent connections, and each port waits 350 seconds after a connection closes before reuse, so size high-traffic backends for connection churn. In managed mode, subnets must be in Availability Zones that AgentCore Gateway supports, which you identify by Availability Zone ID because names map differently per account. Choose the IPv4 or IPv6 address type for the resource configuration deliberately, and test the backend over the family that you choose.
* **Set DNS TTLs for rolling deployments.** VPC Lattice routes by IP address, so a backend whose addresses change during a deployment needs DNS TTLs short enough that the change doesn't break connectivity.
* **Authenticate inbound requests.** A gateway that has private targets requires inbound authorization, with a narrow exception that the documentation describes for gateways that use an interceptor function.
* **Account for cost.** Both modes pay VPC Lattice data processing per GB. Self-managed mode also pays an hourly charge per VPC resource on a service network, so a routing domain that puts several backends behind one resource configuration reduces that charge. See [Amazon VPC Lattice pricing](https://aws.amazon.com/vpc/lattice/pricing/).

Check the target-type constraints before you design around private targets. The private endpoint applies per domain, so a schema that references several private backends can need extra steps, some target types need an AWS Support request to enable private connectivity, and a private API Gateway isn't a native target type, so you export it as an OpenAPI schema and use a routing domain that points to its VPC endpoint. These constraints change as the service evolves, so confirm them in the [VPC egress documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-vpc-egress.html) before you commit to a design.

Account placement decides how a backend in another account is reached. Managed mode reaches it through hub connectivity such as VPC peering, Transit Gateway, or Cloud WAN, which needs non-overlapping CIDRs and widens reach to the whole VPC. Self-managed mode with AWS RAM reaches it without hub connectivity, which is why it is the default in a multi-account environment. The alternative to avoid is a public MCP endpoint with IP allow-lists, which keeps traffic on the internet path and adds compliance scope. An AWS PrivateLink endpoint service with a Network Load Balancer also works, but adds a load balancer to operate, and [VPC Resources replace that pattern](#how-vpc-lattice-relates-to-aws-privatelink) in most cases. For the service-side view of the same pattern, see [Cross-VPC and cross-account service access](../application-networking/service-to-service.md#cross-vpc-and-cross-account-service-access). More patterns are in the [AWS blog post on private connectivity for AgentCore Gateway targets](https://aws.amazon.com/blogs/networking-and-content-delivery/private-connectivity-patterns-for-amazon-bedrock-agentcore-gateway-targets/).

***Key insight:*** *Configure a `privateEndpoint` on the AgentCore Gateway target to keep MCP and API traffic private. Account placement decides the mode: use self-managed mode with AWS RAM sharing for backends in other accounts, and managed mode for same-account backends.*

#### Plan for IPv6 from the start

Create resource gateways as dual-stack. The address type can't be updated after creation, so adding IPv6 later means recreating the gateway. Dual-stack also avoids the limits of an IPv6-only gateway: it requires IPv6-only subnets and a resource with an IPv6 address, and it can't use `IN_VPC` as its *DNS resolution setting*, which domain-name targets in a Route 53 private hosted zone or on a private DNS server need. A dual-stack gateway reaches either an IPv4 or an IPv6 resource, as long as its subnets have both address ranges. With any address type, domain-name targets that resolve to public IPv6 addresses aren't supported.

Consumers and the resource don't need to use the same IP version. The gateway's address type is independent of the consumer's endpoint or service network VPC association, so each side can move to IPv6 on its own schedule. Tunnel endpoints are the exception, because they carry the consumer's packets unchanged inside GENEVE. The endpoint's address type sets only the outer packet. The inner packet's IP version follows the address ranges of the shared network segment, which can have IPv4 ranges, IPv6 ranges, or both, so consumers of a CIDR-range configuration must send inner packets in a version the segment uses.

#### Alarm on metrics and keep access logs as the connection record

VPC Lattice publishes [CloudWatch metrics](https://docs.aws.amazon.com/vpc-lattice/latest/ug/monitoring-cloudwatch.html) for resource gateways, resource configurations, and consumers automatically, to the accounts that own the gateway and the consumer endpoints or service network VPC associations. Alarm on `PortAllocationErrors`, and track `ActiveFlows` per resource configuration and per Availability Zone against the capacity you sized for. A gateway-wide total hides concentration on one backend IP, which is where the limit applies. See [AWS Services Monitoring](../observability/service-monitoring.md#vpc-resources) for the alarm design.

Configure access logging on the service network or resource configuration. Access logs remain the per-connection record: they capture connection attempts, source identity, and auth decisions, which is essential for security auditing and for explaining what an alarm shows. Without them, diagnosing a rejected connection through a resource gateway is significantly harder.

### When to use VPC Resources

VPC Resources are the right choice for any pattern where a small number of provider teams expose specific network resources to a larger number of consumer VPCs or accounts.

Consider VPC Resources when:

* You need to give multiple consumer VPCs or accounts private access to a specific database, cache, message broker, or other TCP endpoint.
* You need to give a vendor or partner account private access to a network segment whose hosts are ephemeral or not known in advance, so enumerating them as single or group configurations is impractical, without opening full network-level routing between the VPCs.
* You want to expose an on-premises resource (reachable through Direct Connect or VPN in the provider VPC) to AWS consumers without extending the underlying hybrid connectivity to every consumer VPC.
* Consumer and provider VPCs have overlapping CIDRs, or you expect they might in the future, and you want to avoid the IP address management burden.
* You want unidirectional access (consumer to resource) without opening a bidirectional network-level path.
* You need access logs for TCP resources, which PrivateLink endpoint services don't provide natively.

For HTTP/HTTPS/gRPC services with routing rules, weighted deployments, and multiple compute backends, use [VPC Lattice services](#application-layer-service-communication-with-amazon-vpc-lattice) instead. Both capabilities can share a single service network.

Within VPC Resources, reach for a CIDR-range configuration only when the segment's hosts are ephemeral or not known in advance. Prefer a single or group configuration through a service network when many consumers should share one association (a CIDR range cannot join a service network, so each consumer needs its own tunnel endpoint), when consumers cannot run GENEVE encapsulation on a host they operate, or when the workload needs auth policies, custom domain names, or non-TCP protocols, none of which the tunnel-endpoint path provides.

#### Migrating from PrivateLink endpoint services to VPC resources

Many teams today expose TCP resources through a PrivateLink endpoint service backed by an NLB in front of the resource. VPC Resources address two limitations of that pattern:

* **Dynamic-IP backends**: resources whose IPs change, such as RDS failover events, Aurora cluster endpoints, or any clustered TCP application, are awkward to keep behind an NLB. A resource configuration can point directly to an RDS ARN or a DNS name and follow the backend as it moves, without an NLB-and-target-group dance.
* **Scale-out consumption**: a PrivateLink endpoint service requires each consumer VPC to create its own interface endpoint. A resource configuration associated with a service network is consumed through the service network association consumers already have (or create once), so adding new consumers does not require per-VPC endpoint configuration.

Migration path:

1. Create a resource gateway in the provider VPC and a resource configuration pointing to the backend (the RDS ARN, DNS name, or IP address).
2. Associate the resource configuration with the service network that represents the provider's domain, and share it via AWS RAM with consumer accounts.
3. Consumers reach the resource through their service network association using the custom domain name.
4. Once all consumers have migrated, decommission the PrivateLink endpoint service and its NLB.

### Combining VPC Lattice Services and VPC Resources

Services and resources live in the same service network construct, and a consumer VPC that associates with a service network can reach both through a single association. This makes them natural partners.

#### Typical pattern: a business domain exposes both

Consider a `payments` service network that contains:

* Several VPC Lattice **services** (HTTP/HTTPS APIs backed by ECS and Lambda): the `payments-api`, `refunds-api`, and `reporting-api`.
* Several VPC Lattice **resources** (TCP endpoints): the `payments-db` (RDS), a `payments-cache` (ElastiCache), and an on-premises `fraud-detection` system accessible through Direct Connect in the provider VPC.

A consumer VPC in a different account needs to:

1. Call the `payments-api` for transaction initiation.
2. Read from `payments-db` for reporting.
3. Forward flagged transactions to the on-premises `fraud-detection` system.

With a single service network association, the consumer reaches all three. The consumer doesn't need network-level connectivity to the provider VPC, doesn't need to worry about CIDR overlap with the provider's database VPC or on-premises network, and gets unified access logging across services and resources.

### Combining VPC Resources with other Networking services

| Combination | VPC Resources handle | Other service handles |
| --- | --- | --- |
| **VPC Resources + VPC Lattice services** | Private TCP access to databases, caches, on-prem endpoints in the same service network | HTTP/HTTPS/gRPC service communication with auth policies and traffic management |
| **VPC Resources + AWS Cloud WAN** | Targeted private access to specific resources, even across overlapping CIDRs | Inter-VPC routing for general traffic, segmentation, and hybrid connectivity |
| **VPC Resources + Transit Gateway** | Exposure of specific resources to consumers without requiring TGW attachments on every consumer VPC | Hub-and-spoke routing for VPCs that need full network-level connectivity |
| **VPC Resources + PrivateLink** | Private access to your TCP resources with IAM auth policies and access logs, no NLB required | Interface and gateway endpoints for AWS services |
| **VPC Resources + Direct Connect / VPN** | Exposure of on-premises resources to AWS consumers through a provider VPC, without extending hybrid connectivity to each consumer VPC | Hybrid connectivity terminating in the provider VPC |
| **VPC Resources + Amazon Bedrock AgentCore Gateway** | Private access from agent gateway targets to MCP servers and internal APIs, with the resource gateway as the only entry point into the VPC | The agent runtime, tool authorization, and the OAuth identity provider |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **Resource configurations documentation**

    ---

    Complete documentation on resource configurations, resource gateways, service network associations, and custom domain names.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc-lattice/latest/ug/vpc-resources.html)

*   :material-dns: **Custom domain names and private DNS**

    ---

    How consumers enable private DNS for resource configurations, how to update those settings after creation, and how VPC Lattice handles private hosted zone reuse and name conflicts.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-configuration.html)

*   :material-file-document-outline: **Resource gateways documentation**

    ---

    Resource gateway sizing, IPv4 addresses per ENI, Availability Zone placement, DNS resolution for domain-name targets, gateways in shared VPC subnets, and the CloudWatch metrics for resource gateways.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc-lattice/latest/ug/resource-gateway.html)

*   :material-school: **Amazon VPC Lattice workshop**

    ---

    Hands-on workshop covering both VPC Lattice services and VPC Resources, including resource gateway and resource configuration setup.

    [:octicons-arrow-right-24: Workshop](https://catalog.workshops.aws/vpc-lattice/en-US)

*   :material-post: **Amazon VPC Lattice blog posts**

    ---

    Architecture patterns and implementation guides covering both services and resources.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/amazon-vpc-lattice/)

*   :material-file-document: **Network segments through PrivateLink**

    ---

    How tunnel endpoints work for CIDR-range configurations, including GENEVE encapsulation requirements, DNS resolution through the tunnel, and Availability Zone placement.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-cidr-ranges.html)

*   :material-file-document: **AgentCore Gateway VPC egress**

    ---

    How Gateway targets reach private MCP servers and internal APIs through VPC Lattice, including managed and self-managed modes, routing domains, and private certificate authorities.

    [:octicons-arrow-right-24: VPC egress for Gateway targets](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-vpc-egress.html)

</div>

## Regional hub-and-spoke with AWS Transit Gateway

[AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) is the established regional hub-and-spoke service for interconnecting VPCs, VPN connections, and Direct Connect gateways through a central point. Instead of creating individual peering connections between every VPC pair (which grows quadratically), each VPC connects once to the hub and inherits routing through Transit Gateway route tables. Route table lookups are destination-based; [Policy-Based Routing](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-policy-tables.html) adds an optional classification step that selects *which* route table handles a flow, matching on source and destination CIDR, port, and protocol, at no additional charge. If your organization already runs Transit Gateway, it continues to be a solid foundation, and it integrates with AWS Cloud WAN when you're ready to scale to a global, policy-driven network.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-hub: **Regional hub**

    ---

    A single Transit Gateway per Region interconnects up to 5,000 attachments (VPCs, VPN, Direct Connect, peering, Connect).

*   :material-routes: **Route tables and policy tables**

    ---

    Multiple route tables per Transit Gateway carve the network into isolated domains (for example, production, development, shared services). Policy tables add first-match rules that pick the route table per flow using source and destination CIDR, port, and protocol.

*   :material-earth: **Inter-Region peering**

    ---

    Transit Gateways in different Regions peer over the AWS global backbone, with static routes controlling what propagates across the peering.

*   :material-account-multiple: **Multi-account sharing via RAM**

    ---

    Share a Transit Gateway across accounts or whole organizational units with AWS Resource Access Manager. Each account attaches its own VPCs while route management stays centralized.

*   :material-lan-connect: **VPN and Direct Connect integration**

    ---

    Terminate Site-to-Site VPN and Direct Connect gateways directly on the Transit Gateway, making hybrid connectivity reachable by every attached VPC through the same hub.

*   :material-ip-network: **Dual-stack support**

    ---

    IPv4 and IPv6 routing are supported across VPC, VPN, Direct Connect, and peering attachments.

</div>

### Transit Gateway Best Practices

#### Build segmentation with purpose-specific route tables

Disable default route table association and propagation on the Transit Gateway, and leave automatic acceptance of shared attachments disabled. At scale, central networking automation should validate each cross-account attachment, approve it, associate it with the route table for its role, and propagate only the destinations that role needs. An attachment that cannot be classified should remain pending or unassociated, with no reachability. Leaving these defaults enabled lets each new attachment join the shared routing domain without the intended control gate.

Apply the controls together:

| Control | How to use it |
| --- | --- |
| **Association** | Create route tables for boundaries such as `production`, `non-production`, `shared-services`, and `inspection`. Associate each attachment with one table based on its role; that table determines how traffic arriving from the attachment is routed |
| **Selective propagation** | Propagate an attachment's routes only into the tables whose sources need to reach it. Propagating every attachment into every table recreates all-to-all connectivity |
| **Static routes** | Use explicit routes where only selected CIDRs should cross a boundary. VPC propagation includes every VPC CIDR, so use static routes for the routable ranges when secondary ranges such as `100.64.0.0/10` must stay local or may overlap elsewhere. Workloads in those ranges reach other networks through a private NAT gateway (see [Keep routable space small and spend non-routable space freely](../foundation/cidr.md#keep-routable-space-small-and-spend-non-routable-space-freely)) |
| **Policy-Based Routing** | Route tables segment traffic by the attachment it arrives from. When routing must instead differ by source, destination, port, or protocol, use [Policy-Based Routing](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-policy-tables.html) to classify flows onto the same purpose-specific route tables |

Participant accounts can request and delete their VPC attachments, but the Transit Gateway owner controls route-table associations. Use [Organizations SCP guardrails](../security/segmentation.md#use-scps-to-prevent-segmentation-bypass) to keep workload attachment changes inside the approved workflow, and restrict route-table and peering changes in the networking account to its deployment role.

#### Attach inspection using a network function attachment

Make a [network function attachment](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-nf-fw.html) the default for centralized inspection on Transit Gateway. It connects the transit gateway directly to an AWS Network Firewall firewall or to a Gateway Load Balancer endpoint service, and creates the endpoints, with appliance mode on, in the Availability Zones you select. Select every Availability Zone where the transit gateway has attachments to avoid cross-AZ inspection. Without an inspection VPC, there are no endpoint route tables where a missing route can send traffic around the firewall or break the return path. Both types of network function attachment, Network Firewall and Gateway Load Balancer, also carry resource context, so firewall rules can [match on VPCs, subnets, and security groups](../security/perimeter-inbound.md#write-firewall-rules-against-resource-context-on-transit-gateway-network-function-attachments) instead of IP addresses. A VPC attachment to an inspection VPC carries none. The hourly charge lands on a different account by type: the Network Firewall owner pays for a firewall attachment, and the attachment owner pays for a Gateway Load Balancer attachment and the endpoints it creates ([pricing](https://aws.amazon.com/transit-gateway/pricing/)).

The attachment [accepts only static routes](https://docs.aws.amazon.com/vpc/latest/tgw/route-traffic-nf-attachment.html), so plan two route-table roles: spoke route tables with static default routes to the attachment, and the route table associated with the attachment, with routes back to every workload VPC. In dual-stack networks, add `::/0` next to `0.0.0.0/0`; without it, IPv6 traffic has no path or goes around the firewall.

Keep the inspection VPC when:

* **The Region doesn't support the attachment** ([availability](https://aws.amazon.com/about-aws/whats-new/2026/11/transit-gateway-gwlb-integration/)).
* **The transit gateway has Encryption Support enabled**, which rejects a Gateway Load Balancer attachment.

Check the [Network Firewall considerations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tgw-firewall-considerations.html) and the [Gateway Load Balancer prerequisites](https://docs.aws.amazon.com/vpc/latest/tgw/manage-nf-attachment-gwlb.html#prereq-nf-attachment-gwlb) for the rest.

To migrate, create the attachment and move the routes in a maintenance window, because moving traffic to a different firewall path can interrupt in-flight connections. Delete the inspection VPC attachment last: routes still pointing at it go to the `blackhole` state and drop traffic.

#### Deploy in a dedicated networking account and share via AWS RAM

Own the Transit Gateway in a dedicated networking account and share it across your organization at the OU level rather than individual accounts. Sharing at the OU level scales automatically as new accounts are added to the OU, and centralizing ownership keeps route table changes in one place. Application accounts attach their own VPCs; the networking team controls the routing.

#### Use dedicated `/28` subnets for Transit Gateway attachments

Create small `/28` subnets in each Availability Zone specifically for the Transit Gateway ENIs. A dedicated subnet keeps the attachment ENIs predictable for NACL and flow log configuration, and the small size reserves minimal address space from the VPC CIDR.

#### Order policy rules from specific to broad, and always end with a catch-all

Rules are evaluated in ascending order, first match wins, so a broad rule at a low number shadows the more specific rules at higher numbers. Leave gaps in the numbering (100, 200, 300) so you can insert rules later without renumbering, and finish with a catch-all matching everything: unmatched traffic is dropped, so an empty policy table is a blackhole for the whole attachment.

Entry quotas are low, so keep the rule set to deliberate exceptions. Check the routing impact before associating a policy table with a Site-to-Site VPN or Connect attachment, which stops route advertisement to that BGP peer; Direct Connect is unaffected. Customer-managed entries are not supported on Transit Gateway-to-Cloud WAN peering attachments, where read-only system entries enforce Cloud WAN's segment isolation instead.

#### Plan for IPv6 from the start

Enable dual-stack on Transit Gateway attachments and propagate IPv6 routes alongside IPv4. Retrofitting IPv6 after attachments are in place requires revisiting every route table and policy rule: an IPv4-only steering rule won't match IPv6 traffic, which then falls through to your catch-all and silently bypasses the inspection path.

#### Enable Amazon CloudWatch metrics and Transit Gateway Flow Logs

Track `BytesIn`, `BytesOut`, `PacketDropCountBlackhole`, and `PacketDropCountNoRoute` in Amazon CloudWatch at minimum; blackhole and no-route drops usually point directly to a missing or incorrect route table entry. Add `PacketDropCountNoPolicy` if you use policy tables; it increments when traffic matches no policy rule, which almost always means a missing catch-all rule. Enable [Transit Gateway Flow Logs](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-flow-logs.html) on the Transit Gateway itself (not just per-VPC flow logs) to get a single, central view of traffic across every attachment, which is faster to query during an incident than stitching together logs from each VPC.

When `PacketDropCountNoPolicy` rises, check [policy drops in Transit Gateway Flow Logs](../observability/internal-traffic.md#choose-fields-for-translation-policy-drops-and-firewall-context). Include `packets-lost-no-policy` in the custom log format before an incident so you can identify the affected flows.

#### Turn on Multipath Resilience on inter-Region peering only when its traffic justifies it

[Multipath Resilience](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone) on an inter-Region peering attachment replicates everything that crosses it, from every route table, and adds a per-GB charge on data sent over it, on top of data processing and inter-Region data transfer ([Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/)). The [quota](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) on peering attachments between the same two transit gateways is fixed, so you can't separate critical and bulk traffic between the same pair. Bulk traffic on a covered attachment also affects the SLA: a minute in which any single flow exceeds the SLA's per-flow rate ceiling isn't measured for any traffic on that path. When the loss-sensitive traffic is a small share of the peering's volume, a [cross-Region VPC peering connection](#use-peering-for-specific-justified-connections-not-as-a-backbone) with Multipath Resilience limits it to that VPC pair. Each side turns it on separately, and either side can turn it off, so have deployment automation check that the combined status is enabled, not only the requester's setting.

### When to use AWS Transit Gateway

Transit Gateway is a good fit for organizations that need regional hub-and-spoke connectivity across a moderate number of VPCs and accounts. It's straightforward to set up and integrates with VPN and Direct Connect for hybrid connectivity.

Consider Transit Gateway when:

* You're connecting VPCs within a single Region or a small number of Regions.
* You need hub-and-spoke routing with segmentation via route tables, or you need forwarding decisions based on source, port, or protocol rather than destination alone.
* You want a proven service with a large ecosystem of reference architectures and existing tooling.
* You have VPN or Direct Connect hybrid connectivity to terminate on the same hub as your VPC attachments.

#### When to start looking at AWS Cloud WAN

Transit Gateway continues to be fully supported and receives new features. There is no urgency to migrate from a working setup. Start looking at AWS Cloud WAN when multi-Region management complexity grows, when you need policy-driven segmentation applied consistently across Regions, or when managing individual Transit Gateways becomes operationally burdensome.

Cloud WAN peers with existing Transit Gateways, so adoption is incremental rather than a one-step switch. See [Migrating from Transit Gateway](#migrating-from-transit-gateway) in the Cloud WAN section for the full walkthrough.

### Combining AWS Transit Gateway with other Networking services

| Combination | Transit Gateway handles | Other service handles |
| --- | --- | --- |
| **Transit Gateway + AWS Cloud WAN** | Regional hub-and-spoke routing during migration (both run side by side) | Global, policy-driven network backbone |
| **Transit Gateway + VPC Lattice** | IP-level routing between VPCs | Application-layer service-to-service communication (HTTP/HTTPS/gRPC) with auth policies and traffic management |
| **Transit Gateway + VPC Resources** | Hub-and-spoke routing for general traffic | Targeted private access to specific TCP resources without requiring a Transit Gateway attachment on every consumer VPC |
| **Transit Gateway + AWS PrivateLink** | Inter-VPC routing | Private access to AWS services (gateway/interface endpoints) and the most widely deployed combination in production today |
| **Transit Gateway + VPC Peering** | Primary network backbone for most VPCs | Direct connectivity for specific VPC pairs with high data transfer volumes, avoiding Transit Gateway data processing charges |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS Transit Gateway documentation**

    ---

    Complete service documentation covering attachments, route tables, peering, sharing, and quotas.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)

*   :material-file-document-outline: **Design best practices**

    ---

    Official design guidance for route table segmentation, attachment topologies, and operational practices.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)

*   :material-post: **AWS Transit Gateway blog posts**

    ---

    Architecture walkthroughs, feature announcements, and implementation guides from the AWS Networking & Content Delivery blog.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-transit-gateway/)

*   :material-currency-usd: **Transit Gateway pricing**

    ---

    Pricing covers attachment hours, data processing per GB, and inter-Region peering data transfer.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/transit-gateway/pricing/)

*   :material-file-document: **Multipath Resilience for Transit Gateway peering**

    ---

    Per-side settings, states, and changes on existing inter-Region peering attachments.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/tgw/enable-multipath-resilience-tgw.html)

</div>

## Private service access with AWS PrivateLink

[AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) provides private connectivity to services without extending your private IP-based network between consumers and producers. It's the established pattern for accessing AWS services and third-party SaaS from within your VPC, and for exposing your own services to other accounts through an ENI-based endpoint.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-ethernet: **Interface endpoints**

    ---

    ENI-based endpoints in your VPC subnets that provide private access to AWS services, third-party SaaS from AWS Marketplace, or your own services hosted in other VPCs and accounts. Each endpoint gets a private IP inside your VPC.

*   :material-gate-open: **Gateway endpoints**

    ---

    Route table entries that direct traffic to Amazon S3 or Amazon DynamoDB through the AWS network without an ENI. Free to create, and they eliminate NAT gateway data processing charges for those services.

*   :material-server-network: **Endpoint services**

    ---

    Expose your own services privately to other accounts by fronting them with a Network Load Balancer or Gateway Load Balancer. Consumers create interface endpoints in their VPCs to reach the service.

*   :material-shield-lock: **Endpoint policies**

    ---

    Resource-based policies that restrict which IAM principals, resources, or actions are accessible through an endpoint for an AWS service that supports them, providing a layer of defense beyond security groups. Endpoints for endpoint services you publish behind a Network Load Balancer always allow full access.

*   :material-dns: **Private DNS**

    ---

    Interface endpoints can override public DNS names for AWS services, making the private path transparent to applications without code changes.

*   :material-ip-network: **Dual-stack support**

    ---

    Interface and gateway endpoints support IPv4 and IPv6 addressing for compatible services.

</div>

### How VPC Lattice relates to AWS PrivateLink

VPC Lattice addresses many of the same use cases as PrivateLink endpoint services (cross-VPC and cross-account service communication), but splits them across two capabilities with higher-level abstractions. VPC Lattice **services** target HTTP, HTTPS, and gRPC workloads. VPC Lattice **VPC Resources** target TCP resources like databases and on-premises endpoints.

| Aspect | PrivateLink endpoint services | VPC Lattice services | VPC Lattice VPC Resources |
| -------- | ------------------------------- | ---------------------- | --------------------------- |
| Primary use case | Any TCP protocol via NLB | HTTP, HTTPS, gRPC services | TCP resources (databases, on-prem endpoints, third-party IPs/DNS) |
| Abstraction level | Network (ENI-based) | Application (service-based) | Resource (configuration + resource gateway) |
| Service discovery | DNS per endpoint | Managed service directory | Custom domain name per resource |
| Access control | Security groups on the consumer's endpoint, plus the provider's allowed-principals list and connection acceptance. Endpoint policies don't apply to endpoint services | IAM auth policies | IAM auth policies (service network level) |
| Traffic management | None (pass-through) | Weighted routing, health checks, routing rules | None (pass-through) |
| Multi-target support | Single NLB/GWLB backend | Multiple target groups (EC2, ECS, EKS, Lambda, ALB) | Single resource or group (IP, DNS, ARN) per configuration |
| CIDR overlap | Allowed | Allowed | Allowed (NATed through resource gateway) |
| Cross-account model | Endpoint per consumer VPC | Service network shared via RAM | Service network or resource configuration shared via RAM |
| Cross-Region | Native cross-Region interface endpoints, to endpoint services in the Regions the provider lists and to supported AWS services | No native cross-Region access; the service network is Regional | No native cross-Region access; resource configurations are Regional |

For new HTTP/HTTPS/gRPC service-to-service communication, VPC Lattice services provide a more complete solution. For new private access to TCP resources such as databases or on-premises endpoints, VPC Resources replace the PrivateLink endpoint service + NLB pattern with a simpler, policy-driven alternative. PrivateLink remains the right choice for accessing AWS services privately (gateway and interface endpoints) and for scenarios where you need ENI-level network integration or the full flexibility of an NLB/GWLB in front of your workload.

### AWS PrivateLink Best Practices

#### Always deploy gateway endpoints for Amazon S3 and DynamoDB

Gateway endpoints are free to create and use. Deploy them in every VPC that accesses S3 or DynamoDB, regardless of size or environment. The route table entry directs traffic through the AWS network, eliminating NAT gateway data processing charges for these high-traffic services. There is no downside to enabling them.

#### Add an S3 interface endpoint for access from outside the VPC

A gateway endpoint for Amazon S3 works only for resources inside the VPC whose route tables point to it. The [S3 documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) states that gateway endpoints don't allow access from on-premises networks, from peered VPCs in other Regions, or through a transit gateway. A team that follows the gateway endpoint recommendation alone ends up with no private S3 path for on-premises, peered-VPC, or Transit Gateway traffic, and that traffic falls back to the internet or a NAT gateway.

Use a gateway endpoint for in-VPC S3 traffic and an S3 interface endpoint for traffic that enters the VPC from outside, in the same VPC. The two types [can coexist in one VPC](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html). Decide these points when you add the interface endpoint:

* **Name resolution.** Interface endpoints give S3 endpoint-specific DNS names, so callers outside the VPC either use those names or resolve the standard S3 names through the endpoint. For on-premises clients, forward the S3 DNS queries to an Amazon Route 53 inbound Resolver endpoint, because the Route 53 Resolver isn't reachable from outside the VPC. Configure the interface endpoint's private DNS so that only the inbound Resolver endpoint uses it, which keeps in-VPC traffic on the free gateway endpoint while on-premises queries resolve to the endpoint's private addresses.
* **Resilience and placement.** Place the endpoint network interfaces in at least two Availability Zones, and only in the zones where callers exist, because each zone's interface adds an hourly charge. Zonal DNS names keep traffic in one zone where that matters.
* **Access control.** Attach an endpoint policy and a bucket policy. The endpoint policy limits what callers can do through the endpoint, and the bucket policy can require requests to come through your endpoints, as in the [S3 bucket policy examples for VPC endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies-vpc-endpoint.html).
* **Cost.** Interface endpoints have hourly and per-GB charges, and gateway endpoints don't. See [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/). Before you route large flows through the endpoint, reduce the data that crosses the boundary: stage or cache data near the compute instead of streaming the same objects repeatedly from on premises or another Region.
* **IPv6.** Choose the endpoint's IP address type for the callers that use it, and test dual-stack callers against it.

An HTTP proxy fleet in front of a gateway endpoint is the alternative that teams build instead. It adds operational overhead and requires client changes, and routing S3 traffic over the internet or a NAT gateway defeats the private path. Use the interface endpoint.

***Key insight:*** *Gateway endpoints serve callers inside the VPC. Add an S3 interface endpoint, in the same VPC, for on-premises, peered-VPC, and Transit Gateway traffic, and reduce the data that crosses the boundary first.*

#### Use Interface Endpoints for frequently accessed AWS services

Reaching AWS APIs through a NAT gateway is a pattern to avoid: you pay NAT data processing for every call, and the path crosses the public endpoint instead of your private network. Use interface endpoints for services your workloads call routinely (STS, KMS, ECR, Systems Manager, CloudWatch Logs) and enable private DNS so applications pick up the private path without code changes.

The key design decision is **decentralized** (each VPC runs its own endpoints) vs **centralized** (a shared endpoint VPC that other VPCs reach via Transit Gateway, AWS Cloud WAN, or peering, with private DNS resolution shared for DNS resolution). Decentralized is the right default: endpoints are local to each VPC, there's no cross-VPC dependency, and the networking stays simple. Centralize only when many small VPCs make low-volume calls to the same services, so the per-VPC endpoint hourly cost dominates; for VPCs with meaningful traffic, inter-VPC data transfer usually cancels the savings.

#### Deploy endpoints in multiple Availability Zones

Create endpoint ENIs in at least two Availability Zones for high availability. An endpoint confined to a single Availability Zone becomes a single point of failure for every workload using it, which is easy to miss until the Availability Zone has a problem.

#### Use endpoint policies for defense in depth

Interface and gateway endpoints for AWS services that support endpoint policies accept a resource-based policy that restricts which principals, resources, or actions are accessible through the endpoint. Use them to scope access even when IAM policies on the caller's side would in principle be sufficient. A common pattern is restricting an S3 gateway endpoint to buckets in your own organization, which blocks accidental or malicious data transfers to third-party buckets.

Two limits shape the design. Not every AWS service supports endpoint policies, and for a service that doesn't, the endpoint allows full access. An endpoint for an endpoint service other than an AWS service, such as one you publish behind a Network Load Balancer or a third-party SaaS offering, also allows full access, so a consumer can't attach an endpoint policy to restrict it. For those endpoints, control access with security groups on the endpoint network interfaces, the provider's allowed-principals list and connection acceptance, and authorization in the application itself. See [Control access to VPC endpoints using endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) for the supported cases.

#### Prefer same-Region access and use cross-Region access as a deliberate exception

PrivateLink can reach an endpoint service in another Region without inter-Region peering, Transit Gateway, or Cloud WAN: the provider hosts the service in one Region and lists the Regions in which it is available, and the consumer picks the service Region when it creates the interface endpoint. Use that for the few services that consumers in other Regions must reach privately. Prefer same-Region access wherever it is possible, because the AWS documentation says it gives lower latency and lower cost than cross-Region access. A provider that can deploy a service in each Region where its consumers live should do that, and treat cross-Region access as the exception.

Check these categories before you design around it, because supported Regions, Availability Zones, and settings change. The [documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html#endpoint-service-cross-region) lists the current values.

| Check | Why it matters |
| --- | --- |
| **Opt-in Regions** | Both the provider (for a supported Region) and the consumer (for the service Region) must have opted in to an opt-in Region first |
| **Availability Zones** | Some Availability Zones don't support cross-Region access, and the provider and consumer don't have to use the same zones. Provider zones are chosen on the Network Load Balancer, so verify them before you publish |
| **Load balancer and protocol settings** | A custom TCP idle timeout on the Network Load Balancer, or UDP fragmentation, makes cross-Region access unavailable |
| **Host Region** | The host Region can't be removed from the supported Regions, and removing another Region stops new endpoints but not existing ones |

PrivateLink manages failover between Availability Zones, not between Regions. For Regional redundancy, deploy the endpoint service in several Regions, enable cross-Region access on each, and fail over in DNS, for example with Amazon Route 53 health checks and failover or latency records. A consumer that points at one service Region has no failover when that Region is impaired.

By default, IAM entities can neither make an endpoint service available in several Regions nor access one across Regions. Grant the `vpce:AllowMultiRegion` permission-only action only to the roles that publish or consume cross-Region services, and check that no service control policy denies it, because both must allow it. Use the `ec2:VpceSupportedRegion` and `ec2:VpceServiceRegion` condition keys in a service control policy or permission boundary to cap which Regions a provider can list and which service Regions a consumer can choose, so that cross-Region reach stays an approved exception.

Interface endpoints can also reach [supported AWS services](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-cross-region-privatelink-support.html) in another Region, with the same permissions and considerations.

Choose among the cross-Region options by what the reader already operates:

| Option | Choose it when | Trade-off |
| --- | --- | --- |
| **Native PrivateLink cross-Region access** | One or a few TCP services must be reachable privately from another Region, you don't operate a routed backbone between those Regions, or CIDRs overlap | Inter-Region data transfer on every GB, a provider charge for each remote Region, and failover between Regions is yours to build |
| **PrivateLink in the provider Region over inter-Region networking** | You already run [Cloud WAN](#policy-driven-network-management-with-aws-cloud-wan), [Transit Gateway peering](#regional-hub-and-spoke-with-aws-transit-gateway), or [VPC peering](#targeted-point-to-point-connectivity-with-vpc-peering) between the Regions and want the endpoint in one place | Needs non-overlapping CIDRs and routing in place, and widens reach to everything the routes allow |
| **[VPC Lattice](#application-layer-service-communication-with-amazon-vpc-lattice) in each Region** | The workload is HTTP, HTTPS, or gRPC, you want identity-based auth policies, and you can run a service network in every Region that has consumers | No native cross-Region access, so a call to another Region still uses one of the two options above |

Cross-Region access adds two charges to the standard endpoint hourly and per-GB charges. The interface endpoint owner pays inter-Region data transfer on every GB, whichever direction it flows, and the service provider pays a fixed hourly charge for each remote Region that has at least one active endpoint, however many endpoints there are. When the provider and consumers are in different accounts, which is the common case, each side sees a different part of the bill. See [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/).

***Key insight:*** *Cross-Region PrivateLink spares you a routed backbone, but it costs more and adds latency compared with same-Region access, and failover between Regions is yours to build. Use it as an exception and guard it with IAM.*

### When to use AWS PrivateLink

AWS PrivateLink is relevant from day one in any AWS environment:

* **Gateway endpoints for Amazon S3 and DynamoDB**: a baseline for every VPC. They're free and they eliminate NAT gateway data processing for those services. They serve only callers inside the VPC; add an [S3 interface endpoint](#add-an-s3-interface-endpoint-for-access-from-outside-the-vpc) for traffic that enters from outside.
* **Interface endpoints for AWS services**: as soon as you have private subnets that need to reach AWS APIs without NAT gateway.
* **Interface endpoints for third-party SaaS**: when a Marketplace provider exposes its service through PrivateLink and you want private access from your VPCs.
* **Endpoint services (exposing your own services)**: when you need private access to a specific service for a known set of consumer accounts, the service is backed by an NLB or GWLB, and you need ENI-level integration in the consumer VPC.

For new cross-account service-to-service patterns, evaluate VPC Lattice first. For HTTP/HTTPS/gRPC services, VPC Lattice services provide auth policies, traffic management, and multi-target support that PrivateLink endpoint services don't offer natively. For private access to TCP resources, evaluate VPC Resources first to avoid the need to run and maintain an NLB in front of the resource and to have access logs at the service network level.

### Combining AWS PrivateLink with other Networking services

| Combination | AWS PrivateLink handles | Other service handles |
| --- | --- | --- |
| **AWS PrivateLink + AWS Cloud WAN** | Private access to AWS services and third-party SaaS inside each VPC | Inter-VPC routing and segmentation |
| **AWS PrivateLink + Transit Gateway** | Private access to AWS services and exposing shared internal services; the most widely deployed combination in production today | Hub-and-spoke routing between VPCs |
| **AWS PrivateLink + VPC Lattice** | AWS service access (gateway and interface endpoints) | Your own service-to-service communication (HTTP/HTTPS/gRPC via VPC Lattice services, TCP via VPC Resources) |
| **AWS PrivateLink + VPC Peering** | Local AWS service access in each peered VPC, maintained independently | Direct IP connectivity between the two VPCs |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS PrivateLink documentation**

    ---

    Complete service documentation covering interface endpoints, gateway endpoints, endpoint services, and endpoint policies.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

*   :material-post: **AWS PrivateLink blog posts**

    ---

    Architecture patterns, feature announcements, and implementation guides from the AWS Networking & Content Delivery blog.

    [:octicons-arrow-right-24: Blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/aws-privatelink/)

*   :material-currency-usd: **AWS PrivateLink pricing**

    ---

    Gateway endpoints are free. Interface endpoints incur an hourly charge per Availability Zone plus data processing per GB. Endpoint services have no PrivateLink charge beyond the NLB/GWLB.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/privatelink/pricing/)

</div>

## Targeted point-to-point connectivity with VPC Peering

[VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) creates a direct network connection between two VPCs, letting traffic flow over private IPv4 or IPv6 addresses as if both VPCs were part of the same network. It's the simplest inter-VPC connectivity option and the right choice for specific, justified pairs, but it should not be your default connectivity strategy. The number of peering connections grows quadratically with the number of VPCs, and peering is non-transitive, so it doesn't scale as a primary connectivity model.

**Key capabilities**:

<div class="grid cards" markdown>

*   :material-arrow-left-right: **Direct VPC-to-VPC connectivity**

    ---

    A one-to-one connection between two VPCs in the same account, different accounts, or different Regions. Uses existing VPC infrastructure, no additional gateway or appliance.

*   :material-speedometer: **No bandwidth bottleneck**

    ---

    Traffic stays on the AWS backbone with no intermediate hop and no per-connection bandwidth limit beyond what the instances themselves can drive. Good for workloads that push the instance network ceiling.

*   :material-cash-off: **No hourly or data processing charge**

    ---

    Same-Region peering has no hourly connection fee and no data processing charge beyond standard cross-AZ data transfer. Cross-Region peering only incurs inter-Region data transfer rates.

*   :material-earth: **Same-Region or cross-Region**

    ---

    Peering works within a Region, across Regions, and across accounts. Cross-Region peering traffic stays on the AWS global backbone.

*   :material-link-variant-off: **Non-transitive**

    ---

    If VPC A peers with VPC B, and VPC B peers with VPC C, VPC A cannot reach VPC C through VPC B. Each pair that needs to communicate requires its own peering connection.

*   :material-ip-network-outline: **No CIDR overlap**

    ---

    Peered VPCs cannot have overlapping CIDR blocks. This constrains peering as a general-purpose backbone in environments where CIDR overlap is hard to avoid.

*   :material-shield-account: **Security group referencing**

    ---

    Same-Region peering lets you reference security groups from the peer VPC in your rules, giving you identity-style access control without IP-based rules.

*   :material-ip-network: **Dual-stack support**

    ---

    IPv4 and IPv6 peering are both supported for same-Region and cross-Region connections.

</div>

### VPC Peering Best Practices

#### Use peering for specific, justified connections, not as a backbone

The non-transitive nature of VPC Peering means connection count grows quadratically. Connecting 10 VPCs in a full mesh requires 45 peering connections, each with its own route table entries in both VPCs. For anything beyond a handful of VPCs, Transit Gateway or Cloud WAN provides centralized management that scales linearly.

Reach for peering when a specific pair of VPCs justifies a dedicated connection:

* **Cost.** Peering has no data processing charge, so a high-volume pair, such as database replication, avoids paying it on Transit Gateway or Cloud WAN for its largest flows.
* **Latency.** Traffic goes straight between the two VPCs, with no hop through a transit gateway or Core Network Edge.
* **[Multipath Resilience](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone) for one application pair.** A cross-Region peering is the narrowest scope Multipath Resilience can have, so you avoid its per-GB charge ([Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)) on everything else between the two Regions. Both sides must turn it on and add a route to the peer that is more specific than the hub route, for IPv4 and IPv6; otherwise traffic stays on the unprotected hub path. The peering bypasses central inspection, so inspect inside the two VPCs.

Don't reach for it as the default way of connecting VPCs.

#### Document every peering connection

Maintain a clear record of why each peering exists, which teams own each side, and what traffic it carries. Peering connections accumulate silently over time, and without documentation they become hard to retire safely. A short justification per connection, reviewed annually, keeps the mesh honest.

#### Restrict routes to the specific CIDR ranges needed

When adding routes for a peering connection, only add the CIDR ranges you actually need to reach, not the entire peer VPC CIDR. This limits the blast radius if either side's network changes and reduces the scope of what the peering actually carries.

#### Use security group referencing in same-Region peering

For same-Region peering, you can reference security groups from the peer VPC in your own rules. This lets you scope access to "instances with tag X in VPC A" rather than to the peer VPC's CIDR, which is both narrower and more stable across IP changes.

#### Monitor with VPC Flow Logs

Enable flow logs on the subnets at both ends of the peering. Cross-VPC traffic patterns are easier to investigate when the logs are already in place than when you're trying to reconstruct them during an incident.

#### Plan for IPv6

If either VPC uses IPv6, configure IPv6 routes in the peering connection alongside IPv4. Enabling IPv6 on an existing peering connection is straightforward, but it's easier to get right when you plan for it at creation time.

### When to use VPC Peering

VPC Peering works well for a small number of specific, justified connections. It's the right choice when:

* Two VPCs exchange large volumes of data and you want to avoid Transit Gateway or AWS Cloud WAN data processing charges.
* You need the lowest possible latency between two specific VPCs, with no intermediate hop.
* You have a simple topology with a handful of VPCs that won't grow into a mesh.
* You're connecting a primary and disaster recovery VPC across Regions and don't want the operational overhead of Transit Gateway peering or AWS Cloud WAN for a single pair.
* One application pair needs [Multipath Resilience](../foundation/regions-azs.md#cross-region-traffic-on-the-aws-backbone) across Regions, and turning it on for the Transit Gateway peering or the Cloud WAN Region pair would charge for all the other traffic between those Regions.

Avoid building your connectivity strategy around VPC Peering if you expect to connect more than a few VPCs. The management overhead and lack of transitive routing make it impractical as a primary connectivity model, and most organizations that start with peering at scale end up migrating to Transit Gateway or AWS Cloud WAN.

### Combining VPC Peering with other Networking services

| Combination | VPC Peering handles | Other service handles |
| --- | --- | --- |
| **VPC Peering + AWS Cloud WAN** | Direct connectivity for specific VPC pairs (for example, high-throughput database replication) to avoid data processing charges on the backbone | Primary network backbone with policy-driven segmentation |
| **VPC Peering + Transit Gateway** | Direct connectivity for specific VPC pairs with high data transfer volumes, bypassing Transit Gateway data processing | Hub-and-spoke routing for the rest of the network |
| **VPC Peering + VPC Lattice** | Direct IP-level traffic between the two peered VPCs | Service and resource communication through the VPC Lattice data plane, independent of the peering |
| **VPC Peering + AWS PrivateLink** | Direct IP connectivity between the two VPCs | Local PrivateLink endpoints maintained independently in each peered VPC |

### Documentation

<div class="grid cards" markdown>

*   :material-file-document: **VPC Peering documentation**

    ---

    Complete documentation covering creating peering connections, route table updates, limitations, and security group referencing.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)

*   :material-file-document: **Multipath Resilience for VPC peering**

    ---

    Per-side settings, states, and cross-account acceptance on cross-Region VPC peering connections.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/peering/enable-multipath-resilience-peering.html)

*   :material-file-document-outline: **Peering limitations**

    ---

    The explicit limits and constraints of VPC Peering, including non-transitivity and CIDR overlap rules.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html#vpc-peering-limitations)

</div>

## Building your connectivity stack

Real-world AWS networks combine multiple connectivity services. Rather than choosing a single option, build a connectivity stack where each service operates at the layer where it provides the most value.

The services covered in this page are complementary layers, not competing alternatives.

![Connectivity stack showing three tiers: Application and Resource Layer (VPC Lattice, VPC Resources, PrivateLink), Network Layer (Cloud WAN, Transit Gateway), and Targeted Connections (VPC Peering)](../assets/connectivity/connectivity-stack.png)
/// caption
Connectivity stack — [Drawio Source](../assets/connectivity/connectivity-stack.drawio)
///

### New environments

Organizations building a new multi-account AWS network have the opportunity to start with services designed for scale from the beginning:

1. **Network backbone**: AWS Cloud WAN provides centralized, policy-driven network management across Regions and accounts from day one, avoiding the need to stitch together individual Transit Gateways later.
2. **Service communication**: VPC Lattice services let application teams connect HTTP/HTTPS/gRPC workloads across VPCs and accounts with IAM auth policies and traffic management, without waiting for network-level changes.
3. **Private resource access**: VPC Resources expose databases, caches, and on-premises endpoints to consumer VPCs and accounts through service networks, with overlapping CIDRs supported and no NLB to maintain (for single, group, and ARN configurations; CIDR-range configurations are reached directly through a tunnel endpoint rather than a service network).
4. **AWS service access**: PrivateLink gateway endpoints for S3 and DynamoDB in every VPC (free), plus interface endpoints for frequently used AWS services in private subnets, and an [S3 interface endpoint](#add-an-s3-interface-endpoint-for-access-from-outside-the-vpc) where on-premises, peered-VPC, or Transit Gateway traffic needs a private S3 path.
5. **Targeted connections**: VPC Peering for specific VPC pairs where direct low-latency or high-throughput communication justifies a dedicated connection.

### Existing environments

Organizations running Transit Gateway and PrivateLink have working foundations that don't need to be replaced:

1. **Transit Gateway** remains fully supported and capable. Focus on optimizing route table segmentation and monitoring, and consider policy tables where you need selective inspection or source-based path selection without re-architecting attachments. Evaluate AWS Cloud WAN when multi-Region management complexity grows. AWS Cloud WAN peers with existing Transit Gateways, so adoption can happen incrementally without disrupting current connectivity.
2. **PrivateLink** gateway and interface endpoints for AWS services remain the right pattern regardless of your network connectivity approach.
3. **VPC Lattice services** can be adopted for new HTTP/HTTPS/gRPC service-to-service communication alongside existing PrivateLink endpoint services. No migration required for what's already working.
4. **VPC Resources** are a natural replacement for PrivateLink endpoint services fronting TCP resources (databases, message brokers, on-premises endpoints). Migrate incrementally by creating resource configurations alongside existing endpoint services, shifting consumers, and decommissioning the NLB-backed endpoint services once migration is complete.
