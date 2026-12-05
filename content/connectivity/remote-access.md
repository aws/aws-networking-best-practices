# Remote Access

!!! info "Prerequisites"
    This section assumes familiarity with [Amazon VPC](../foundation/vpc.md) and [AWS Organizations](../foundation/organizations.md). Review those topics first if you're new to AWS networking fundamentals.

AWS offers two ways to give users access to private applications: network access, which places the device on the network, and zero-trust application access, which exposes one application per policy decision. Both work the same whether or not your environment has hybrid connectivity, and they differ in what the user is given.

**Network access** gives the user a place on the network. The device receives an IP address, and what it can reach is decided by routes and authorization rules, so reachability is broad and standing for the life of the connection. It fits administrators who work across many hosts and ports, non-TCP protocols, and applications that identify clients by IP address. In AWS, [AWS Client VPN](#aws-client-vpn) provides it.

**Zero-trust application access** gives the user access to an application, never to the network. Every request is authenticated and authorized against identity and device posture, and the application is reachable only through that policy point, so a compromised credential or device exposes one application, not a network range. The policy point can be run by AWS, with [AWS Verified Access](#aws-verified-access), or by a [partner Security Service Edge (SSE) solution](#partner-sse-solutions), which applies the same policy to private, SaaS, and internet access. A partner SSE solution reaches your AWS network through [Amazon VPC SSE connect](#managed-connectivity-with-amazon-vpc-sse-connect), a managed attachment to your Transit Gateway or Cloud WAN network, or through [connectivity you build yourself](#self-built-connectivity-to-the-provider).

For new application access, prefer zero-trust application access. It scales better across many applications and users, removes the burden of maintaining VPN clients and endpoint certificates, and enforces per-request policy that is hard to replicate at the network layer. Choose the option by where your access policy already lives. If your users and branches already go through an SSE provider, extend that provider to AWS rather than adding a second policy point, and connect it through SSE connect when the provider is generally available; keep self-built connectivity for providers in preview, or providers and Regions that SSE connect doesn't cover yet. Otherwise, start with Verified Access. Keep network access for the cases that genuinely need it.

## AWS Client VPN

AWS Client VPN is a managed OpenVPN-compatible service that gives end users a network-level connection into a VPC. Each connected client receives an IP address from a client CIDR you configure, and can reach resources in the associated VPC (and, through transit paths, other VPCs and on-premises networks). Authentication supports Active Directory, SAML-based federation with identity providers such as AWS IAM Identity Center, and certificate-based mutual authentication.

Client VPN fits when users genuinely need network-layer reachability: administrators who need ad-hoc access across many hosts and ports in a subnet (not a single managed application), tools that require direct IP connectivity or non-TCP protocols, or legacy applications that authenticate clients by IP address. It also fits established workflows where users are already trained on a VPN client and the applications haven't been refactored for identity-aware access.

### AWS Client VPN Best Practices

#### Use split-tunnel by default

Unless a specific compliance requirement justifies full-tunnel, use split-tunnel so only AWS-destined traffic goes through Client VPN and general internet traffic exits the client's local network directly. Full-tunnel multiplies egress cost and concentrates load on the VPN endpoint. Split-tunnel also improves the user experience — latency-sensitive traffic (video calls, streaming) stays on the local internet path.

#### Define authorization rules, not just routes

Client VPN authorization rules control which users can reach which destinations. Route tables alone allow traffic to flow; without matching authorization rules, users can still reach destinations that their role shouldn't access. Design authorization rules around job functions: administrators get SSH/RDP access to management subnets, developers get access to application VPCs, and general users get access only to the specific applications they need.

#### Plan the client CIDR to avoid conflicts

The client CIDR (the IP range assigned to connected VPN clients) must not overlap with the VPC CIDR, any peered VPCs, on-premises networks, or other VPN client pools. Use a dedicated range from your IPAM plan — a `/16` from the `172.16.0.0/12` space is a common choice that avoids conflicts with the `10.0.0.0/8` space typically used for VPCs and on-premises.

#### Scale by endpoint count, not just Availability Zone

A Client VPN endpoint supports many concurrent connections, but sizing should account for peak simultaneous users, not just steady-state. Monitor `ActiveConnectionsCount` and `CrlDaysToExpiry` in CloudWatch. For organizations with thousands of concurrent users, consider multiple endpoints segmented by user population or application group.

#### Combine identity with device posture

Authenticating the user alone trusts whatever device they happen to be on. Pair identity with device posture so access also depends on the device's security health (compliance status, disk encryption, firewall), raising the bar from "a trusted user" to "a trusted user on a healthy device" for posture-sensitive user populations. Posture is enforced continuously; checked when a device connects and re-evaluated for the life of the session, so a device that drifts out of compliance is disconnected rather than trusted until it next reconnects. It is a separate policy layered on top of your Client VPN authorization rules, not a replacement, so you maintain both.

See [Device posture for AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/device-posture.html) for the signals a device can be checked against and how to define the policy.

#### Confirm client and provider coverage before enforcing posture

Posture gating narrows what can connect, so validate it against your fleet first. It requires the AWS provided client, so third-party OpenVPN clients cannot reach a posture-gated endpoint. Posture also comes from a supported device trust provider, and provider and OS coverage varies — confirm your fleet is covered before you enforce, checking the [supported device trust providers](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/device-posture-providers.html) page for the current list. Then run the policy in shadow mode, which logs what it would decide without blocking anyone, so you can catch devices that would be locked out before enforcement does it for real.

## AWS Verified Access

AWS Verified Access provides zero-trust access to corporate applications without a VPN client. Users reach an application through a browser or an application-specific client, and Verified Access evaluates every request against a policy that combines identity (from AWS IAM Identity Center or a third-party identity provider) and device posture (from an integrated device-trust provider such as CrowdStrike or a mobile-device-management vendor). Requests that don't satisfy the policy are rejected. Requests that satisfy it are forwarded to the application.

Verified Access supports both web-based applications (HTTP/HTTPS) and non-web applications reached over TCP, SSH, or RDP. Web applications are reached through a standard browser with no client to install; non-HTTP(S) endpoints require the [Verified Access Connectivity Client](https://docs.aws.amazon.com/verified-access/latest/ug/connectivity-client.html) on the user's device. The policies are centrally managed in AWS, expressed in Cedar policy language, and evaluated per-request against identity, device posture, and request context, so every individual request is authorized on its own rather than inheriting the standing reachability of a network connection.

### AWS Verified Access Best Practices

#### Start with Verified Access when you don't already use an SSE provider

Where your users don't already go through an SSE provider, AWS Verified Access is the preferred option for new application access because:

* **No VPN client to deploy, distribute, or maintain on endpoints.** Users reach applications through standard clients they already use (browsers or protocol-specific clients).
* **Per-request policy evaluation** with identity and device posture, instead of the standing network reachability a VPN connection grants once posture passes.
* **Comprehensive logging** of every access attempt (allow and deny), with reason, user, and device context. This is harder to reconstruct from VPN connection logs plus application logs separately.
* **Simpler operational model** at scale. Onboarding a new application means adding a Verified Access endpoint and a policy, rather than expanding VPN authorization rules and re-propagating routes.

#### Integrate device trust from day one

Verified Access policies are most valuable when they combine identity *and* device posture. Connect a device-trust provider (CrowdStrike, Jamf, or another MDM/EDR vendor) at deployment time, not as a later enhancement. A policy that only checks identity is little better than a traditional SSO check; adding device posture (the signals your device-trust provider reports, such as OS patch level, disk encryption, or an EDR/compliance status) is what makes Verified Access genuinely zero-trust.

#### Use Cedar policies for fine-grained, auditable access control

Cedar, the policy language Verified Access uses, supports conditions on user attributes, group membership, device posture signals, and request attributes (IP, time, application). Write explicit policies per application rather than broad "allow all authenticated users" rules. Fine-grained policies are easier to audit, easier to explain to compliance teams, and reduce the blast radius of a compromised credential.

#### Migrate from Client VPN incrementally

Where Verified Access doesn't fit today, Client VPN remains available, and the two can coexist during migration. The recommended pattern:

1. Deploy Verified Access for new applications from day one
2. Migrate existing applications to Verified Access as their lifecycle allows (typically during the next major update or security review)
3. Gradually reduce Client VPN scope to the cases that genuinely require network-layer reachability (a routable IP inside the VPC, arbitrary hosts and ports, non-TCP protocols)
4. Consolidate on Verified Access over time as the application portfolio modernizes

The [Client VPN and Verified Access interoperability patterns](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-client-vpn-and-aws-verified-access-migration-and-interoperability-patterns/) cover these migration paths in detail.

## Partner SSE solutions

A Security Service Edge (SSE) provider delivers zero-trust access to private applications together with secure internet and SaaS access, from one policy point that the provider operates. Users and branches connect to the provider solution, the solution authenticates them, applies policy and inspects traffic, and can apply source NAT. Allowed traffic for private applications is then forwarded into your AWS network. The AWS design decision is how that traffic reaches your network: through Amazon VPC SSE connect, the managed option and the recommended one for providers that are generally available, or through connectivity you build and operate yourself.

### Managed connectivity with Amazon VPC SSE connect

[Amazon VPC SSE connect](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) connects a Transit Gateway or Cloud WAN core network to an SSE provider through a managed attachment, with no tunnels or connector appliances to operate. The provider peers with SSE connect in the Regions you select, and users reach private applications in any attached network from wherever they enter the provider's service.

AWS provides the connectivity only. User authentication, inspection, security policy, and source NAT are done by the provider, under your agreement with it. Supported providers and Regions differ; check the providers listed in AWS Marketplace for SSE connect before you plan. Evaluate providers that are in preview before you rely on them, and don't build production user access on them.

### SSE connect Best Practices

#### Check the attachment prerequisites and split the work by owner

Transit Gateway and Cloud WAN each put their own limits on the SSE connect attachment. Check the limits for the service you use, and agree who owns each step before you create the attachment. In both cases the SSE connect owner creates the attachment.

* **Transit Gateway:** the transit gateway must have encryption support, 1:1 NAT, and policy-based routing disabled ([prerequisites](https://docs.aws.amazon.com/vpc/latest/tgw/create-sse-connect-attachment.html)). If yours uses any of them, it can't take the attachment. A separate transit gateway for SSE connect, connected to yours by [peering](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html#tgw-route-table-peering), is an option, but peering supports only static routes. Plan the route exchange in both directions as static routes, and confirm what the provider learns with `GetSseConnectRoutes` before you move users. The SSE connect owner is the only one who can delete the attachment. When another account owns the transit gateway, that account shares it through AWS RAM, accepts the attachment, and associates and propagates its routes.
* **Cloud WAN:** there are no feature prerequisites, but you get one SSE connect attachment per core network, and it serves the whole core network ([limitations](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html#cloudwan-sse-attachment-limits)). The core network policy owner adds the network function group, the attachment policy rule, and the `send-to` actions. The attachment's tags can't change after creation, and an attachment without the tag the rule matches shows as available but carries no traffic, so agree the tags with the policy owner first.

#### Decide where the provider's default routes land

The attachment brings `0.0.0.0/0` and `::/0` together with the provider's source NAT ranges, when the provider assigns them, and you can't take the ranges that return traffic needs without the default routes. Anything without a more specific route, east-west included, then goes to the provider, so design user access and internet egress together.

* **Transit Gateway:** the provider learns the routes of the associated route table, so associate the attachment with one that holds only the application prefixes users should reach, and propagate only into route tables that return traffic to users. An existing static default route keeps precedence, per address family. Don't create static routes to the attachment.
* **Cloud WAN:** a `send-to` action shares the segment's prefixes with the provider and brings the provider's `0.0.0.0/0` and `::/0` into the segment. More specific routes still take their direct path. Use `send-to` only on segments where egress through the provider is acceptable, or put the applications users reach in a dedicated segment. The attachment can't be used with `send-via`.

#### Plan the prefixes you expose

The provider learns every prefix in the Transit Gateway route table associated with the attachment, or in every Cloud WAN segment with a `send-to` action for it. Control the count by choosing which VPCs propagate into that route table, or which segments send to the provider, and check it against the current [SSE connect quotas](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-quotas.html). Plan IPv4 and IPv6 prefixes together: the provider can reach an application over an address family only if that family's prefix is in the route table or segment. Prefixes advertised through attachments on the same SSE connect must not overlap.

#### Allow the provider's source NAT ranges

Traffic from users arrives from the provider's source NAT ranges, not from user addresses. Allow every range listed as type `SNAT` in `GetSseConnectRoutes`, IPv4 and IPv6, in security groups, network ACLs, host firewalls, and application allowlists. Flow logs show those addresses too, so per-user attribution lives in the provider's logs.

#### Confirm routes before moving users

Routes appear only after the account link is `LINKED` and the Region's peer is `HEALTHY` ([troubleshooting](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-troubleshooting.html)). Before you move users, confirm both, and check that the expected IPv4 and IPv6 routes, including both default routes, are present with `SearchTransitGatewayRoutes` or the Cloud WAN routing information on the AWS side, and `GetSseConnectRoutes` for what the provider exchanges. After you move users, monitor them as described in [AWS Services Monitoring](../observability/service-monitoring.md#amazon-vpc-sse-connect).

#### Account for every cost layer

SSE connect charges per Region per hour and per subscribed user per month, as reported by the provider ([Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)). Transit Gateway or Cloud WAN attachment and data processing charges apply as usual, and the provider bills its subscription separately. When you compare it with Client VPN or Verified Access, include the provider subscription, because your organization usually pays it already for SaaS and internet access.

### Self-built connectivity to the provider

Build the connectivity yourself when your provider isn't supported by SSE connect or is still in preview, or SSE connect doesn't cover the Regions you need. It is the same routed design as [external security-provider egress](internet.md#external-security-provider-egress), in the other direction: the provider sends user traffic into your network instead of receiving workload traffic from it. Two shapes are common:

* **Tunnels from the provider** to Transit Gateway or Cloud WAN over Site-to-Site VPN, or Connect when the provider edge is reached through a VPC-hosted appliance. One set of tunnels serves every network behind the hub.
* **Provider connector appliances in your VPCs**, which open outbound connections to the provider so that no inbound routing is needed. Each VPC, or group of VPCs, needs its own connector deployment, which becomes hard to operate across many VPCs.

For the tunnel shape:

| Decision | Recommended design | Why |
| --- | --- | --- |
| **Routing boundary** | Place the provider attachments in a dedicated Transit Gateway route table or Cloud WAN segment. If the same provider also carries internet egress, reuse the external routing domain from the egress design | User traffic from the provider has a different trust boundary from on-premises and VPC-to-VPC traffic |
| **Route exchange** | Advertise only the application prefixes users should reach, summarized where the hub supports it (Cloud WAN routing policies), and learn the provider's source NAT ranges. Accept the provider's default route only if the provider is also your internet egress path | A default route accepted for user access pulls internet-bound and unmatched east-west traffic to the provider |
| **Source identity** | Allow the provider's source NAT ranges in security groups, network ACLs, host firewalls, and allowlists | Traffic arrives from the provider's addresses, so per-user attribution lives in the provider's logs |
| **Resilience and monitoring** | Use tunnels to separate provider points of presence, with ECMP for equal paths or BGP preference for active/standby. Alarm on [`TunnelState`](../observability/service-monitoring.md#site-to-site-vpn) and confirm advertisements in the provider's BGP view | When a provider location withdraws its routes, users move to the next path only if that path has the right routes and capacity |
| **Capacity and cost** | Size against per-tunnel throughput and per-attachment route quotas ([Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html), [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html), [Cloud WAN](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-quotas.html)), and count tunnel and attachment hours, processing, and data transfer out | Tunnels are the throughput and route-scale limit of this design, and you operate them |

When your provider becomes generally available on SSE connect in your Regions, plan the move to SSE connect: the routing domain and the prefix plan carry over, and the tunnels or connectors go away.

## When to use each service

**A partner SSE solution** is the right choice when:

* The organization already routes its users and branches through an SSE provider
* You want one policy point for private, SaaS, and internet access, enforced by the provider

Connect it through Amazon VPC SSE connect when the provider is generally available for workforce access and your applications are reached through Transit Gateway or Cloud WAN. Use self-built tunnels or connectors where the provider is in preview, or where SSE connect doesn't cover the provider or Region yet.

A partner SSE solution is **not** the right choice when the organization doesn't route its users through an SSE provider (use Verified Access), or when users need a routable IP address inside the VPC (use Client VPN).

**AWS Verified Access** is the right choice when:

* The organization doesn't already route its users through an SSE provider
* Users need access to web applications (HTTP/HTTPS) or TCP/SSH/RDP services
* You want per-request authorization (identity, device posture, and request context evaluated on every request) rather than periodic re-evaluation of a standing network connection
* You want to eliminate VPN client deployment and maintenance

**AWS Client VPN** is the right choice when:

* Applications require full network-layer IP reachability (not just application-level access)
* Users need access to broad network ranges rather than specific applications
* Legacy protocols or workflows depend on the user having a routable IP inside the VPC
* The organization has established VPN-based workflows that haven't been migrated yet

AWS Client VPN is **not** the long-term answer for application access. For any new application, start with zero-trust application access and use Client VPN only for the genuine network-layer cases.

## Documentation

<div class="grid cards" markdown>

*   :material-file-document: **AWS Client VPN documentation**

    ---

    Complete service documentation covering endpoints, authentication methods, authorization rules, and split-tunnel configuration.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/vpn/latest/clientvpn-user/what-is.html)

*   :material-file-document-outline: **AWS Verified Access documentation**

    ---

    Complete service documentation covering endpoints, policies in Cedar, identity and device trust providers, and supported application types.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html)

*   :material-post: **AWS Client VPN and Verified Access interoperability patterns**

    ---

    Four migration and interoperability patterns for running Client VPN and Verified Access side by side during a transition.

    [:octicons-arrow-right-24: Blog post](https://aws.amazon.com/blogs/networking-and-content-delivery/aws-client-vpn-and-aws-verified-access-migration-and-interoperability-patterns/)

*   :material-currency-usd: **AWS Verified Access pricing**

    ---

    Per-application-hour and per-GB data processing charges for Verified Access endpoints.

    [:octicons-arrow-right-24: Pricing](https://aws.amazon.com/verified-access/pricing/)

*   :material-file-document-multiple: **Amazon VPC SSE connect documentation**

    ---

    How SSE connect peers with your provider, account linking, routing, monitoring, and quotas, with the Transit Gateway and Cloud WAN attachment pages.

    [:octicons-arrow-right-24: User Guide](https://docs.aws.amazon.com/network-manager/latest/sse-connect/what-is-sse-connect.html) / [Attachments and routing](https://docs.aws.amazon.com/network-manager/latest/sse-connect/sse-connect-attachments-routing.html) / [Transit Gateway attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-sse-connect.html) / [Cloud WAN attachments](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-sse-attachment.html)

</div>

## Related pages

**Relationship to other Connectivity topics:**

* **[Internet Connectivity](internet.md#external-security-provider-egress)**: Self-built connectivity to an SSE provider mirrors the external security-provider egress design, and an SSE connect attachment brings the provider's default routes into your network, so user access and internet egress through the same provider are designed together.
* **[Hybrid & Multi-Cloud Connectivity](hybrid-multicloud.md)**: Hybrid connectivity provides the infrastructure-level path between on-premises and AWS. Remote access provides the user-level path to applications. The two are independent: Client VPN, Verified Access, and partner SSE solutions work without any hybrid connectivity in place.

**Relationship to Security topics:**

* **[Network Segmentation](../security/segmentation.md)**: Verified Access auth policies and SSE provider policies provide identity-based segmentation at the application boundary. Client VPN authorization rules provide network-level segmentation for VPN users.
