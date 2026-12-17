# DNS Architecture

!!! info "Prerequisites"
    This section assumes familiarity with [Amazon VPC](vpc.md), [AWS Organizations](organizations.md), and [CIDR Planning](cidr.md). Review those pages first if you're new to AWS networking fundamentals.

Amazon Route 53 Resolver handles every DNS query made from within a VPC — answering queries for private hosted zones, forwarding queries for on-premises domains over hybrid connections, and resolving public internet names, all without deploying any DNS infrastructure. In a multi-account AWS environment, DNS decisions cascade into service discovery, hybrid connectivity, and security posture: a misconfigured forwarding rule silently breaks resolution for an entire account, an unshared private hosted zone makes a service invisible to consumers in other VPCs, and the absence of DNS Firewall leaves every workload able to resolve (and therefore reach) any domain on the internet.

DNS in AWS operates across three layers that must be designed together: **resolution** (how queries are answered), **sharing** (how DNS configuration reaches all accounts), and **security** (how DNS is used as a control point for outbound traffic). Route 53 Resolver is the resolution engine, Route 53 Profiles distribute configuration at scale, and Route 53 Resolver DNS Firewall applies domain-based filtering at the DNS layer.

## Key capabilities

<div class="grid cards" markdown>

*   :material-dns: **Route 53 Resolver**

    ---

    The default recursive resolver in every VPC. Answers queries for private hosted zones, forwards queries for on-premises domains via Resolver endpoints, and resolves public DNS — all automatically.

*   :material-share-variant: **Route 53 Profiles**

    ---

    Distribute private hosted zone associations, Resolver forwarding rules, and DNS Firewall rule groups across accounts at the OU level. New accounts inherit DNS configuration automatically. A VPC can take more than one Profile, evaluated in priority order, so the security and networking teams can each own one.

*   :material-lock: **Private hosted zones**

    ---

    DNS namespaces visible only to associated VPCs. Used for internal service names, split-horizon DNS (different answers for internal vs. external queries), and custom domain names for VPC Lattice and PrivateLink endpoints. The Advanced tier adds Change Guardrails, Change History, and public DNS fallback for names the private zone doesn't define.

*   :material-arrow-right-bold: **Resolver endpoints**

    ---

    Inbound endpoints let on-premises DNS servers resolve AWS private hosted zones. Outbound endpoints let VPC workloads resolve on-premises domains by forwarding to on-premises DNS servers.

*   :material-earth: **Route 53 Global Resolver**

    ---

    A managed DNS resolver for clients outside your VPCs, such as branch offices, on-premises sites, and remote users. Resolves public domains and private hosted zones from anycast addresses in the Regions you choose, with DNS filtering, over the internet or over AWS Cloud WAN.

*   :material-shield-lock: **DNS Firewall**

    ---

    Domain-based filtering at the DNS resolution layer. Block, allow, or alert on queries to specific domains before the workload ever connects. The cheapest and broadest egress control available.

*   :material-ip-network: **Dual-stack support**

    ---

    Resolver endpoints, forwarding rules, and DNS Firewall all support both IPv4 and IPv6. AAAA records in private hosted zones work alongside A records for dual-stack workloads.

</div>

## Best Practices

### Resolution architecture

#### Use Route 53 Resolver as the sole DNS resolver for all VPCs

Every VPC gets a Route 53 Resolver at the VPC+2 address automatically. Do not deploy custom DNS servers (BIND, Active Directory DNS, CoreDNS outside of Kubernetes) as the primary resolver for VPC workloads. Custom resolvers add an operational burden (patching, scaling, monitoring), introduce a single point of failure that Route 53 Resolver does not have, and bypass Route 53 features (DNS Firewall, query logging, Resolver rules). The only justified exception is Active Directory-joined Windows workloads that require AD DNS for domain-joined resolution — and even those should forward non-AD queries back to Route 53 Resolver.

#### Design forwarding rules for hybrid DNS resolution

When workloads in AWS need to resolve on-premises domain names (for example, `corp.example.com`), create Resolver outbound endpoints and forwarding rules that send those queries to on-premises DNS servers over Direct Connect or VPN. Conversely, when on-premises workloads need to resolve AWS private hosted zone names, create Resolver inbound endpoints that on-premises DNS servers forward to. For branch offices, on-premises sites, and remote users that you want to serve from one multi-Region anycast address set, [Route 53 Global Resolver](#global-resolver-for-clients-outside-vpcs) is the alternative to per-Region inbound endpoints. Outbound endpoints are still required for VPC workloads that resolve on-premises domains.

Design the forwarding rules to be as specific as possible. Forward `corp.example.com` to on-premises, not `.` (the root). A wildcard forward rule sends all DNS traffic to on-premises, which adds latency to every query, creates a dependency on hybrid connectivity for all DNS resolution, and bypasses DNS Firewall for forwarded queries.

#### Deploy Resolver endpoints across multiple Availability Zones

Resolver inbound and outbound endpoints create ENIs in the subnets you specify. Deploy at least two ENIs across two Availability Zones for each endpoint. A single-AZ endpoint is a single point of failure for all DNS resolution that depends on it — which in hybrid environments means all cross-boundary name resolution fails if that Availability Zone has an issue.

***Key insight:*** *DNS is the most failure-sensitive dependency in any network. A 30-second DNS resolution failure causes cascading timeouts across every service that makes outbound calls. Design DNS infrastructure for the same availability standard as your most critical workload.*

### Global Resolver for clients outside VPCs

#### Use Route 53 Global Resolver for branch offices, on-premises sites, and remote users

Route 53 Global Resolver answers DNS queries from authorized clients outside your VPCs. It resolves public domains and the private hosted zones you associate with a DNS view, and clients reach it on anycast IP addresses that route each query to the closest of the two or more Regions you select. If a Region becomes unavailable, queries fail over to the next closest Region ([how it works](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-how-it-works.html)). Clients use one set of addresses instead of per-Region forwarding rules, and DNS filtering applies to these clients through the view.

Choose between Global Resolver and Resolver inbound endpoints by where the clients are and what already exists:

* Choose Global Resolver for multi-Region anycast, no per-Region forwarding, and DNS filtering for clients that are not in a VPC.
* Keep inbound endpoints when resolution must stay inside specific VPCs, or when you run an existing resolver estate that you are not replacing.

Keep VPC workloads on the VPC Resolver as described above. It is built in, works with Route 53 Profiles, per-VPC DNS Firewall, and Resolver query logging, and has no access-source authorization to manage. This is a recommendation, not a limitation: the [AWS blog](https://aws.amazon.com/blogs/networking-and-content-delivery/hybrid-dns-with-amazon-route-53-global-resolver-for-private-connections-on-aws-cloud-wan/) shows VPC instances querying Global Resolver over Cloud WAN. If you send VPC workloads to Global Resolver anyway, you manage a second authorization model and a second place to apply filtering and logging, and you give up the per-VPC controls. Outbound endpoints and forwarding rules are still how VPC workloads reach on-premises domains.

Plan cost before you choose the number of Regions. The [Route 53 pricing page](https://aws.amazon.com/route53/pricing/) bills a charge per Region per hour and a charge per query, and bills internet access and private (Cloud WAN) access separately.

Plan IPv6 from the start. The resolver address type is IPv4 by default, and dual-stack adds IPv6 anycast addresses ([CreateGlobalResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53globalresolver_CreateGlobalResolver.html)). Choose dual-stack when clients or sites use dual-stack or IPv6, and treat IPv6 access sources as their own dimension on the [quotas page](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-load-balancer-limits.html), separate from IPv4 access sources.

#### Choose the access path and keep authorization narrow

A global resolver can be reached over the internet, over AWS Cloud WAN, or both. Over the internet, authorize clients with access sources (CIDR ranges, for DNS over port 53 (Do53), DNS over TLS (DoT), and DNS over HTTPS (DoH)) or access tokens (DoT and DoH only), as described in [managing access controls](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-managing-access-controls.html). Use access sources for offices and VPN egress with predictable addresses, and tokens for mobile or remote users whose addresses change. Access sources rely on trusting the source IP address, so keep the ranges as narrow as the clients allow.

If every client is on a private network, turn public IP connectivity off so the resolver is reachable only from a connected core network. There are two ways to do this ([CreateGlobalResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53globalresolver_CreateGlobalResolver.html)). Disabled with the anycast addresses kept reserved lets you re-enable public access later with the same addresses. Disabled with the addresses released frees them, so clients configured with those addresses stop working and the resolver cannot get the same addresses back. Use reserved unless you are certain you do not need the addresses again.

#### Plan the Cloud WAN connection deliberately

Connecting a core network endpoint makes the core network's segments available as access sources in every Region where the resolver runs, so connect only core networks you trust as DNS sources. Plan the following before you create the endpoint ([core network endpoints](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-core-network-endpoints.html), [AWS blog](https://aws.amazon.com/blogs/networking-and-content-delivery/hybrid-dns-with-amazon-route-53-global-resolver-for-private-connections-on-aws-cloud-wan/)):

* One global resolver connects to one core network through one core network endpoint.
* The endpoint needs at least two Regions, taken from the resolver's Regions. The number of private IP addresses per endpoint is limited, so check the [quotas page](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-load-balancer-limits.html). Each IP address can be associated with a different subset of Regions, which lets you steer clients to different Regions and gives them a second IP for redundancy. Associate each IP address with two or more Regions so it can fail over.
* Keep resolver IP addresses from conflicting with the network's CIDR blocks or the core network's inside CIDR blocks, and do not route public IP addresses externally. If they overlap, traffic to the resolver address can follow the wrong route.
* Align the Region sets deliberately. Only Regions that are part of both the global resolver and the core network can provide resolution, so a Region present in only one of them gives clients no resolution path from that Region.
* Use core network policy version 2026.10 or later so queries route to the closest Region. With that version, Cloud WAN breaks ties between equivalent cross-Region routes with a default Multi-Exit Discriminator (MED). If you have not set a routing preference, traffic to destinations with multiple equivalent routes can shift to a different Region once, when the update takes effect. Set the preference with an edge location routing policy before you update to keep traffic on the intended path. See [policy versions](https://docs.aws.amazon.com/network-manager/latest/cloudwan/cloudwan-policies-json.html#cloudwan-version-json).
* Map DNS views to segments on purpose. Clients in a segment are authorized through the view whose access source references it.
* If the resolver does not run in the Region of a Direct Connect interface, queries are ECMP'd across all the resolver's Regions on the same continent instead of going to the closest one. Consider running the resolver in the Regions where your Direct Connect interfaces terminate.
* Transit Gateway and Direct Connect gateway topologies can also use a private connection to the resolver, as long as there is a path from the transit gateway to the Cloud WAN network.

#### Use DNS views to separate client groups

A DNS view has its own access sources, tokens, firewall rules, and private hosted zone associations ([managing DNS views](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-manage-dns-views.html)). Create separate views for groups with different security needs, locations, or device types, and give each view only the zones and access it needs. Three view settings need a deliberate choice:

* **DNSSEC validation** applies to public domains only. Invalid signatures return `SERVFAIL`.
* **EDNS Client Subnet** sends a partial client address (up to a /24 for IPv4 or a /48 for IPv6) to authoritative servers. It can improve CDN routing, and it is a privacy trade-off.
* **Firewall fail open** is disabled by default, so queries are blocked when firewall rules can't be evaluated. Enable it only where availability matters more than filtering.

Four quota dimensions shape the view layout, and the [quotas page](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-load-balancer-limits.html) has the current values:

* **DNS views per resolver** limits how finely you can split client groups. Merge groups with the same security needs rather than creating a view for each office.
* **Firewall rules per view** limits how much filtering policy one client group can carry. Use domain lists to keep the rule count low.
* **Access sources per resolver** limits how many separate ranges you can authorize. Summarize ranges where the clients allow.
* **Total access source CIDR size per resolver** cannot be raised. Wide ranges consume this budget and also widen who can query, so authorize the narrowest ranges that cover your clients.

#### Apply DNS filtering and logging to these clients too

DNS Firewall rules in a view can allow, alert on, or block queries using custom or AWS managed domain lists, plus advanced protections against domain generation algorithms and DNS tunneling. This complements Route 53 Resolver DNS Firewall in VPCs; it does not replace it. Query logging is off unless you set an observability Region when you create the resolver ([CreateGlobalResolver](https://docs.aws.amazon.com/Route53/latest/APIReference/API_route53globalresolver_CreateGlobalResolver.html)). Without it there is no DNS record of what these clients resolved, which removes the forensics and detection value this practice describes. Logs go to a single destination Region you choose ([use cases](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-cloud-resolver-use-cases.html)), so pick that Region with your audit and retention requirements in mind. Deliver them to Amazon CloudWatch Logs, Amazon Data Firehose, or Amazon S3.

***Key insight:*** *The access and authorization model, meaning who may query and through which view, drives every other Global Resolver decision. Settle it before Regions, addresses, and logging.*

### Multi-account DNS sharing

#### Use Route 53 Profiles for multi-account DNS distribution

Route 53 Profiles let you group private hosted zone associations, Resolver forwarding rules, and DNS Firewall rule groups into a Profile that you share via AWS RAM at the OU level. New accounts added to the OU inherit the full DNS configuration automatically.

Without Profiles, sharing DNS configuration across accounts requires per-account private hosted zone associations (one API call per VPC per hosted zone), per-account forwarding rule shares, and per-account DNS Firewall associations. That automation is fragile and hard to audit. Profiles replace it with a first-class operation.

#### Split Profiles by function, not by team

A VPC can be associated with more than one Profile, so a separate team can own a resource type end to end: for example, the security team owns a Profile with the DNS Firewall rule groups, and the networking team owns one with the private hosted zones and Resolver rules. Start with one shared Profile and split only for that reason. Each Profile-VPC association is billed separately ([Route 53 pricing](https://aws.amazon.com/route53/pricing/)), and the number of Profiles per VPC is limited by a [quota](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html#limits-api-entities-route53-profiles) that also counts associations in `FAILED` or `DELETING` status. A VPC at the quota can't take another owner's Profile, so a Profile per application team doesn't scale. For many application teams, keep one shared Profile and delegate with granular IAM permissions (see [Manage private hosted zones at scale](../application-networking/service-to-service.md#manage-private-hosted-zones-at-scale)).

VPC Resolver evaluates a VPC's Profiles in priority order, lowest value first. For private hosted zones, Resolver rules, and DNS Firewall rule groups, it uses only the first Profile that matches the query and skips the rest, even one with a more specific match ([how Profile settings are prioritized](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/profiles.html#profiles-priority)). DNS Firewall rule groups associated directly with the VPC are evaluated as well. A block rule in a lower-priority security Profile is never reached if a higher-priority Profile also matches. Zones and rules associated directly with the VPC compete with the winning Profile's match: the most specific domain wins, and the direct association wins a tie, so leftover direct associations from before the move to Profiles can override a Profile. Query logging is the exception: every Profile logs. Design so that priority never decides the answer:

* Put each resource type, and each Profile-level setting such as DNSSEC validation, in one Profile only.
* Give the DNS Firewall Profile the highest priority (the lowest value) as a safeguard: if someone later adds a DNS Firewall rule group to another Profile, the security Profile's rules are still the ones evaluated.
* Leave gaps between priority values so you can insert a Profile later.

***Key insight:*** *Split by resource type, not by team. The first matching Profile hides the rest.*

#### Share DNS views through AWS RAM, not Route 53 Profiles

Global Resolver has its own sharing model. A DNS view can be shared through AWS RAM so other accounts can associate their own private hosted zones with it without transferring ownership of the zone or the view ([sharing DNS views](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-sharing-dns-views.html)). This is separate from Route 53 Profiles, which cover VPCs. Four points matter for governance:

* **Grant associate-only by default.** Use the default AWS RAM managed permission, which lets the consumer view the shared view and associate its own hosted zones. The other managed permissions let a consumer update, enable, or disable the shared view, and a change to the view affects every client of that view in every Region. Granting more than association is a governance risk, not a convenience.
* **Default to central ownership of zone associations.** A shared view lets consumers publish names that resolve for every client of the view. Have the networking account associate the zones, and use consumer-owned associations only for delegated sub-zones. Per-account zones fragment the namespace, as described below.
* **Residency.** The consumer's hosted zone ID and domain name are copied to every Region where the owner's resolver runs, including opt-in Regions the consumer has not enabled, so share views only with accounts you trust and check data residency requirements.
* **Stopping a share is not removal.** Stopping the share does not remove existing associations: they keep resolving until the owner or the consumer removes them.

#### Centralize private hosted zone ownership in the networking account

Create and manage private hosted zones in your centralized networking account. Share them to consuming accounts through Route 53 Profiles. This gives the networking team control over the authoritative DNS namespace while letting application teams create records in delegated sub-zones where appropriate.

The alternative — letting each account create its own private hosted zones — fragments the namespace, creates resolution conflicts when zones overlap, and makes DNS Firewall and query logging harder to implement consistently.

This also applies to VPC Lattice resource configurations: if a consumer VPC has a private hosted zone for the same domain as a custom domain name that VPC Lattice would manage, VPC Lattice reports `PrivateDnsAlreadyExists` and leaves your zone unchanged. See [Use custom domain names for stable consumer contracts](../connectivity/within-aws.md#use-custom-domain-names-for-stable-consumer-contracts) for how to resolve the overlap. AWS documentation does not say whether a zone delivered through a Route 53 Profile triggers this, so test your layout before relying on either outcome.

#### Design your internal namespace hierarchy deliberately

Choose a single internal domain (for example, `internal.example.com`) and create sub-zones per environment, Region, or service domain. A well-designed hierarchy makes DNS records self-documenting and enables route-based resolution policies:

```
internal.example.com           (root, networking account)
├── prod.internal.example.com  (production services)
├── dev.internal.example.com   (development services)
└── hybrid.internal.example.com (on-premises forwarding)
```

Avoid flat namespaces where hundreds of records pile into a single zone. Avoid overly deep hierarchies that create long, unreadable FQDNs. Two to three levels below the root is the sweet spot.

#### Use public DNS fallback for split-horizon zones instead of copying public records

Without fallback, a private hosted zone answers for its whole domain in every associated VPC, so every public name that VPC clients need has to be copied into it and kept in sync. [Public DNS fallback](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-public-dns-fallback.html) removes that copy. It is a setting on a private hosted zone that uses the Advanced tier, off by default, and upgrading the tier doesn't turn it on. The setting propagates asynchronously, and you can check its status. Resolver caches also delay the effect: a name that returned NXDOMAIN shortly before you turn fallback on keeps failing until its negative cache entry expires, and after you turn it off, cached public answers keep resolving until their TTLs expire. VPC Resolver still checks the private zone first. Only when the zone doesn't contain the queried name at all (NXDOMAIN) does it retry the query against public DNS, wherever the public domain is hosted. The private zone then holds only the names that differ inside AWS. Use it when a private zone overrides a few names of a public domain. The setting covers every VPC associated with the zone, directly or through Route 53 Profiles, and DNS Firewall rules still apply to queries that fall back.

Because only a missing name falls back, build the zone around that rule:

* **Define every record type for an overridden name.** Once the private zone has any record for `app.example.com`, it owns that name. A query for a type the zone lacks gets an empty answer (NODATA), not the public record, so a private `A` record without an `AAAA` record leaves IPv6 clients with no answer (see [Include AAAA records alongside A records](#include-aaaa-records-alongside-a-records-in-private-hosted-zones)). Create `AAAA`, and `MX` or `TXT` where clients query them, alongside each override.
* **Copy the apex records clients need, and avoid wildcards.** The zone apex always exists in the private zone because of its SOA and NS records, and a wildcard record matches every name that has no record of its own, so neither falls back. Subdomains the zone delegates with NS records don't fall back either.
* **Expect no fallback for a forwarded domain.** A Resolver forwarding rule for the same domain takes precedence, so fallback never runs. Choose either the forwarding rule or fallback for a domain.
* **Enable it on every overlapping zone.** With overlapping zones such as `example.com` and `prod.example.com`, the setting of the zone that answers for the name applies.

Keep fallback off when the domain is internal only, or when a missing private name must fail rather than resolve publicly: with fallback on, a mistyped private name can reach a public endpoint. AWS documentation doesn't say how fallback answers appear in Resolver query logs, so validate that before you alarm on NXDOMAIN rates.

***Key insight:*** *The private zone is always checked first, and only names it doesn't contain fall back. Once you override a name, define every record type clients need for it, including AAAA.*

### Route queries by Availability Zone

#### Use AZ-affinity records to keep queries in their Availability Zone

Traffic that crosses Availability Zones adds latency and data transfer charges. [AZ-affinity routing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-azaffinity.html) answers each query with the record for the Availability Zone it comes from. Use it when each Availability Zone has its own endpoint, such as instances or separate load balancers, and clients resolve through VPC Resolver.

All records in a group share one name and type, and Route 53 answers with the first healthy one in this order: Availability Zone, Zone Group (the Availability Zone's group, such as `us-east-1-zg-1`), Region, Partition, then Global. The Region record covers clients in the same Region, so a Partition record only answers queries from other Regions. Start with one record per Availability Zone, a Region record, and a Global record. Without the Region record, an unhealthy zonal record falls straight to Global. A Region record that lists every zonal IP address keeps returning the failed one, so make it an alias to health-checked records with Evaluate target health set, or point it at an endpoint that drops unhealthy targets itself, such as a load balancer. Without a Global record, unmatched queries get an empty answer (NODATA).

* **Use Availability Zone IDs, not names.** A name such as `us-east-1a` maps to a different zone in each account; an ID such as `use1-az1` doesn't.
* **Attach a health check to every record.** A record without one always counts as healthy, so Route 53 never falls back past it, and if every matching record is unhealthy, Route 53 answers with the most specific anyway. For alias records, set Evaluate target health. Standard health checkers can't reach private IP addresses, so private targets need a [private endpoint health check](#use-private-endpoint-health-checks-for-dns-failover-of-private-and-hybrid-endpoints) in the [account that owns the records](#place-the-health-check-source-in-the-account-that-owns-the-records), or a check based on a CloudWatch alarm.
* **Publish zonal `AAAA` records alongside zonal `A` records.** A group has one record type, so a dual-stack service needs both sets. With zonal `A` records only, IPv6 clients get the Global `AAAA` answer, which isn't zonal, so their traffic still crosses Availability Zones. Without a Global `AAAA` record, IPv6-only clients get no answer.
* **Use one short TTL across the group.** Every record must have the same TTL, and a long one keeps clients on a record Route 53 stopped returning because it is unhealthy ([failover TTLs](#use-private-endpoint-health-checks-for-dns-failover-of-private-and-hybrid-endpoints)).
* **Know the limits.** No Local Zones, Wavelength Zones, Outposts, or Traffic Flow policies, and it isn't access control. Queries that don't come through VPC Resolver, such as queries from the internet, match only the Global record.
* **Expect hybrid queries to follow the inbound endpoint's Availability Zone.** A query that arrives through a [Resolver inbound endpoint](#design-forwarding-rules-for-hybrid-dns-resolution) gets the record for the Availability Zone of the endpoint IP address that received it. AWS documentation doesn't describe this; it is observed in testing, so verify it in your own design. Put endpoint IP addresses in every Availability Zone that has a zonal record, and spread on-premises forwarders across all of them.
* **For a single Network Load Balancer, use NLB Availability Zone DNS affinity.** The [attribute](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-load-balancer-attributes.html) already returns the NLB's IP address in the client's Availability Zone. Use AZ-affinity records between separate endpoints or load balancers ([NLB best practices](../application-networking/load-balancing.md#network-load-balancer-best-practices)).
* **Test from each Availability Zone.** The console's DNS checking tool and the `TestDNSAnswer` API don't support these records, so query VPC Resolver from an instance in each Availability Zone.

Each health check is billed per month, plus each optional feature such as HTTPS, string matching, or the fast request interval. Private endpoint health checks add a health check source billed per Availability Zone association per hour ([Route 53 pricing](https://aws.amazon.com/route53/pricing/), [sharing sources](#decide-the-sources-configuration-up-front)). The charges grow with the number of zonal records and the saving with cross-AZ traffic, so for a low-traffic service the checks can cost more than they save.

***Key insight:*** *Zonal answers reach only queries that come through VPC Resolver. The Global record answers everything else.*

### DNS failover for private and hybrid endpoints

#### Use private endpoint health checks for DNS failover of private and hybrid endpoints

Amazon Route 53 private endpoint health checks probe a private IP address or domain name over HTTP, HTTPS, or TCP from a health check source: network interfaces that Route 53 places in a VPC you choose. When a target fails, Route 53 marks its records in the private hosted zone unhealthy, and the routing policy answers with a healthy endpoint. Use them for active-passive failover of internal APIs, databases, targets behind internal load balancers, and on-premises endpoints over AWS Direct Connect or AWS Site-to-Site VPN, with no public IP address on the target. They replace a custom loop of a CloudWatch alarm and a Lambda function that updates records through the Route 53 API, which takes minutes to fail over and is code you maintain.

Detection takes about the [request interval times the failure threshold](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-creating-values.html). The fast request interval shortens it, at an extra charge. Clients then move only when their cached answer expires, so the failover time they see is detection plus the record TTL. Keep TTLs short on failover records.

Private endpoint health checks are **not** the right choice when:

* **The target has a public endpoint.** Use public health checks.
* **Health combines several checks.** Calculated health checks currently can't reference private endpoint health checks ([availability at launch](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-private-endpoints.html#health-checks-private-endpoints-scope)). For a signal a probe can't measure, such as error rate or queue depth, use a health check based on a CloudWatch alarm.
* **Clients don't resolve through Route 53.** On-premises clients follow the failover only if they resolve through Route 53, for example through Resolver inbound endpoints or Route 53 Global Resolver. If on-premises DNS is authoritative for the name, they never see the failover.

For configuration, see [Private endpoint health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-private-endpoints.html) and [Health check sources](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-check-sources.html).

#### Place the health check source in the account that owns the records

A private endpoint health check, its health check source, and the records it is associated with must be in the same account. Cross-account association isn't supported, so the account that owns each hosted zone decides where its checks and sources live:

* **Records in the networking account.** In the [centralized model](#centralize-private-hosted-zone-ownership-in-the-networking-account), records in zones that the networking account owns need their checks and sources in the networking account. Use a shared-services VPC in that account that [reaches every target through AWS Transit Gateway or AWS Cloud WAN](https://aws.amazon.com/blogs/networking-and-content-delivery/fast-failover-with-amazon-route-53-private-endpoint-health-checks/). A check created in a workload account can't be associated with those records.
* **Records in delegated sub-zones.** Where an application account owns a sub-zone, its records need checks and a source in that application account, in a VPC with its own reach to the targets.
* **Quotas concentrate in one account.** Centralizing puts every team's checks against the networking account's quotas for health checks per account and health check sources per account, and each source has its own ceiling on the checks that use it. When a quota is reached, new failover records can't get a check. Plan against the total across teams and check the current [health check quotas](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html#limits-api-entities-health-checks).
* **Reach crosses segmentation.** A source that reaches every target needs routes into every Transit Gateway route table or Cloud WAN segment that holds a target. Give the source VPC its own route table or segment that reaches the target networks without connecting them to each other, and make the targets' security groups and network ACLs the control point: allow only the source's subnets, on the health check port.

#### Place health check sources outside the failure domain they monitor

A private endpoint health check runs only from its source's Region, and its status, CloudWatch metrics, and alarms are in that Region. Each check uses one source, and calculated health checks can't combine private checks, so a record gets the resilience of where its one check's source runs, not of several sources. A service event in that Region can affect your ability to health-check endpoints from it, and the Developer Guide doesn't describe how an individual check behaves during such an event.

Place sources so that one Regional event can't affect both a target and the check that watches it:

* **Spread sources across Regions.** Create sources in more than one Region, so that an event in one Region affects only the checks that use that Region's sources ([Regional considerations](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-private-endpoints.html#health-checks-private-endpoints-regional)).
* **Use a source VPC with connectivity to another Region.** With VPC peering or Transit Gateway, a source in one Region can check targets in another Region, so the check doesn't have to run in the target's Region.
* **Check the primary from outside its Region.** For cross-Region disaster recovery, run the source that checks the primary in the DR Region over that connectivity, so the event that fails the primary doesn't also impair its check. This follows from the Developer Guide's Regional guidance. The guide doesn't state it as a recommendation for disaster recovery.
* **Alarm in the source's Region**, where the check's status and metrics are.

A source covers a fixed set of Availability Zones. If a VPC spans more Availability Zones than one source covers, targets in the remaining Availability Zones need an additional source.

#### Treat the network path from the source as part of the check

A private endpoint health check measures reachability from its source, not from the clients. Anything on the path that fails or drops traffic looks like a failed target:

* **Network access.** Security groups and network ACLs must allow traffic from the source to the targets, and the source's security groups must allow the traffic in both directions ([launch blog](https://aws.amazon.com/blogs/networking-and-content-delivery/fast-failover-with-amazon-route-53-private-endpoint-health-checks/)). For on-premises targets, firewalls on the Direct Connect or VPN path play the same role, although the AWS documentation names only security groups and network ACLs. If any of them drops health check traffic, the check reports a healthy target as unhealthy and fails over the record.
* **Hybrid path failure.** A Direct Connect or VPN failure between the source and an on-premises target marks the target unhealthy, even for clients that can still reach it, such as on-premises clients that resolve through inbound endpoints. Build the hybrid path to the same redundancy standard as the target.
* **FQDN resolution.** For targets checked by domain name, Route 53 resolves the name only through the VPC's Route 53 Resolver, not through custom DNS servers in the DHCP options set. The VPC must have DNS resolution enabled and a primary IPv4 CIDR block in a private range. A name that only on-premises DNS resolves needs a Resolver forwarding rule, a private hosted zone association, or a check on the IP address instead, or the check fails.
* **IPv6.** A check by domain name looks up the name's A record and probes only that IPv4 address. If a dual-stack target's IPv6 path breaks, the check stays healthy and Route 53 keeps returning the AAAA record, so IPv6 clients fail. If the name has no A record, the check fails with "DNS resolution failed". Give AAAA records their own check on the target's IPv6 address, and allow the source's IPv6 range in the target's security groups and network ACLs. A source in a dual-stack VPC can probe IPv6 targets. The AWS documentation doesn't state whether a source supports IPv6-native subnets, so validate that before relying on it.

#### Decide the source's configuration up front

After you create a health check source, you can't change its VPC, subnets, or security groups, so decide them before the first check depends on the source. Before you create sources:

* **Manage them as code.** Define sources and their checks in infrastructure as code, so replacing a source is a controlled change, not a manual migration.
* **Keep the service-linked role permission.** Every request to create or delete a source calls `iam:CreateServiceLinkedRole` for `AWSServiceRoleForRoute53PrivateHealthChecks`, even after the role exists. If an SCP, permission boundary, or pipeline role blocks it, the request fails.
* **Share sources to control cost.** A source is charged per Availability Zone association per hour while it exists, whether or not checks use it, so the charge scales with the number of sources and the Availability Zones they cover. Each check is charged per month, plus a charge for each optional feature, such as HTTPS, string matching, or the fast request interval ([Route 53 pricing](https://aws.amazon.com/route53/pricing/)). A few shared sources per Region cost less than one per team, and during a replacement you pay for both sources.

***Key insight:*** *A private endpoint health check reports only what its source can reach. Put the source in the account that owns the records, outside the target's failure domain, on a path that fails only when the target does.*

### DNS security

#### Deploy DNS Firewall in every VPC

Route 53 Resolver DNS Firewall is the cheapest and broadest egress control in AWS. It evaluates every DNS query made from a VPC against domain lists (managed threat intelligence lists from AWS, or your own custom lists) and can block, allow, or alert. Because virtually all outbound connections start with a DNS lookup, blocking resolution of a malicious domain prevents the connection from ever being attempted.

Deploy DNS Firewall rule groups via Route 53 Profiles so every VPC in the organization gets the same baseline protection. If the security team owns DNS Firewall, it can keep the rule groups in its own Profile associated alongside the networking Profile, with the highest priority so no other Profile hides its rules (see [Split Profiles by function, not by team](#split-profiles-by-function-not-by-team)). Layer with Network Firewall or third-party inspection for traffic that bypasses DNS (hardcoded IPs, DNS-over-HTTPS).

Beyond the managed threat lists, an [Automated Allowlist rule](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/firewall-advanced-automated-allowlists.html) is the practical route to allow-list mode (permit only approved domains and block the rest) when you do not know every domain your workloads need. DNS Firewall lists the domains your VPCs queried during a look-back period, and you review and approve them instead of writing the list from scratch. The rule requires the DNS Firewall Advanced tier and enforces nothing until you add a block-all rule after it, which you add only after you review the list, because an earlier block-all rule blocks legitimate traffic. See [Build the allow list with an Automated Allowlist rule](../security/outbound.md#build-the-allow-list-with-an-automated-allowlist-rule) in Outbound Controls for the rule order and the checks before you block.

For detailed DNS Firewall best practices and integration with other egress controls, see [Outbound Controls](../security/outbound.md).

#### Enable Resolver query logging for visibility and forensics

Resolver query logging captures every DNS query made from associated VPCs — the query name, type, response code, source IP, and timestamp. Deliver logs to S3 for cost-effective retention and Athena querying, or to CloudWatch Logs for real-time alerting on suspicious resolution patterns (queries for known C2 domains, high-frequency NXDOMAIN responses, unusual query volumes from a single source).

Query logging is the DNS equivalent of VPC Flow Logs: it provides a complete record of what your workloads tried to reach by name. Without it, investigating DNS-related incidents (exfiltration over DNS tunneling, C2 callbacks, misconfigured forwarding) requires guesswork.

#### Turn DNS query logs and DNS Firewall activity into metrics and alarms

To alert on DNS activity rather than just retain it, deliver Resolver query logs to CloudWatch Logs: metric filters, Contributor Insights, and Logs Insights run on log groups, not on the S3 copy you keep for forensics. DNS Firewall also publishes per-VPC and per-rule-group query-volume metrics to CloudWatch every few minutes, which you can alarm on directly without parsing logs.

Alarm on a baseline you establish, not a fixed count: query logs record only unique queries, so lookups answered from the cache are not logged and counts run low. Treat this as detection, not prevention — it sees only what reaches the resolver, so DNS-over-HTTPS and hardcoded-IP traffic bypass it; keep Network Firewall or other inspection for those.

### Protecting critical records

#### Protect critical records from accidental change

Route 53 record set protection rejects any `ChangeResourceRecordSets` request that creates, updates, or deletes records with a protected name and type, in public and private hosted zones. The protection applies to every principal, including those with full Route 53 permissions, so a direct change is blocked and a deliberate extra step is forced. It prevents accidents and is not a security boundary: a principal with broad permissions, such as `route53:*`, can also delete the protection and then change the record (see the permission guidance below). Use it for records that rarely change and would cause an outage if changed by mistake, such as the apex records of a production domain, MX records, and records that route traffic to critical endpoints. Protect only the few records where a mistake is expensive. Each protection turns a routine change into a privileged two-step change, and the number of protections per hosted zone is limited by a [quota](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html#limits-api-entities-records), so protecting broadly slows down routine changes and can exhaust that quota.

Know how it behaves before you rely on it:

* **Scope is name and type.** One protection covers every record with that name and type, whatever its set identifier. You can't protect only some of a set of weighted records. The type is part of the scope: a protection on `A` doesn't cover `AAAA` for the same name, so a dual-stack name needs one protection for each. With only `A` protected, someone can still change or delete the `AAAA` record, and IPv6 clients fail while IPv4 clients keep working, which is a partial outage that is hard to spot.
* **Rejection is whole-batch.** If any change in a request touches a protected name and type, Route 53 rejects the entire request with `InvalidChangeBatch` and applies none of it. A change that touches a protected record fails in the AWS CLI, the AWS SDKs, and AWS CloudFormation; the [Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrset-protection.html#rrset-protection-blocked-changes) and the [CloudFormation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-route53-recordsetprotection.html#aws-resource-route53-recordsetprotection--remarks) name the error differently (`InvalidChangeBatch` and `ResourceConflict`), so don't key a runbook or alarm to one error name.
* **CloudFormation updates are ordered.** CloudFormation deletes a removed protection only in its cleanup phase, after it changes the record, so a stack update that changes a protected record and removes its protection fails. Adding a protection and changing the same record in one update can leave the stack in a failed rollback state, and changing a protection's comment replaces it, so the record is unprotected during the replacement. A protection that stays behind, for example with `DeletionPolicy: Retain`, blocks deleting the record and fails teardown. Ship record changes and protection changes as separate stack updates or pipeline stages, and let one pipeline own removal of stray protections. The CloudFormation reference describes the procedures.
* **A protection can reserve a name.** You can create one for a name and type that has no records yet, which stops anyone from creating that record.
* **Write a useful comment.** The optional comment, whose length is limited, appears in the error when a change is rejected. Say why the record is protected and whom to contact.

Changing a protected record is deliberate: delete the protection, make the change, then create the protection again. A protection can't be edited, so changing its comment also means deleting and recreating it. Plan this into your change process and runbooks. Until the protection is recreated, any principal with change permission can alter the record, and if the change step fails and nothing recreates the protection, the record stays unprotected with no signal. Have automation treat delete, change, and recreate as one unit that restores the protection on failure, and alert on `DeleteResourceRecordSetProtections` calls: [AWS CloudTrail](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/logging-using-cloudtrail.html) logs requests to create, delete, and list protections.

Protections are only as strong as who can remove them. Any principal with `route53:DeleteResourceRecordSetProtections` on the hosted zone can delete any protection in it, and the three record set protection actions (create, delete, and list) support only the hosted zone resource and no service-specific condition keys. Grant that permission to a small set of administrators and consider denying it to everyone else. In an AWS Organizations environment where a networking account owns the hosted zones, apply a [service control policy](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) (SCP) deny at the OU that contains the accounts that own hosted zones, and exempt the central DNS or networking admin role. SCPs don't apply to the management account, and because the actions have no condition keys you can't allow removal of some protections and deny others in the same zone. The protection is only as strong as the broadest delete grant.

A hosted zone that has any protections, including protections on names with no records, can't be deleted. Add a step to teardown automation that lists and deletes the protections first.

Protections don't change how Route 53 answers DNS queries. They only control changes to records.

***Key insight:*** *Record set protection prevents accidents, not deliberate changes. It is only as strong as the control over who can delete protections.*

For the console and CLI steps, see [Protecting records from changes](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrset-protection.html). For an example policy that denies removing protections, see [Example 5: Deny removal of record set protections](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/access-control-managing-permissions.html#access-policy-example-deny-delete-rrset-protections).

#### Protect delegation NS records only where a resolver follows them

A delegation NS record in a parent zone matters only when a resolver follows it to reach the sub-zone's name servers. Protect it in those cases and skip it elsewhere.

**Public delegation: protect the record.** Internet resolvers learn a public sub-zone's name servers from the NS record in the parent zone. If someone changes or deletes that record, the whole sub-zone stops resolving even though its own records are intact. When the parent zone's account delegates a subdomain to a zone in an application account, a protection in the parent zone keeps routine automation and the application account's roles from altering the delegation. Recreating a sub-zone gives it a new set of name servers unless the zone uses a reusable delegation set. When the name servers change, updating the parent record requires removing the protection first, which is the deliberate step protection is meant to force. If the sub-zone is signed with DNSSEC, also protect its DS record in the parent zone. A protection covers one record type, so protecting `NS` leaves `DS` open, and a missing or wrong DS record makes validating resolvers fail for the whole sub-zone. Recreating a signed sub-zone also creates a new key-signing key and needs a new DS record in the parent. See [Routing traffic for subdomains](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-routing-traffic-for-subdomains.html) for how the delegation works and [Enabling DNSSEC signing and establishing a chain of trust](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-enable-signing.html) for the DS record.

**Private zones hosted in AWS: don't rely on the record.** Route 53 Resolver answers a query from the most specific private hosted zone that matches the name and is associated with the VPC, so a private sub-zone resolves through its VPC association, not through an NS record in the parent zone. Deleting that NS record doesn't make the sub-zone unresolvable. Removing the sub-zone's VPC association does. Protecting the NS record therefore adds nothing for the central parent zone with sub-zones pattern described earlier on this page. No record protection exists for VPC associations, so control them with IAM instead. Deny `route53:DisassociateVPCFromHostedZone` and, where Route 53 Profiles distribute the zone, `route53profiles:DisassociateResourceFromProfile` and `route53profiles:DisassociateProfile` to everyone except the roles that own the Profiles: the central DNS admin role and, if the security team owns a separate DNS Firewall Profile, the security team's role. Apply the deny with an SCP that covers the accounts where these calls are made. The Profile actions typically run in the accounts that own the VPCs, which can be different from the OU that holds the hosted zones. The deny also stops application teams from detaching a Profile or association themselves, so route those requests, including VPC teardown, through the central DNS admin role. See [Considerations when working with a private hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-considerations.html) for the matching rules.

**Private zones delegated to external name servers: protect the record.** When a private hosted zone delegates a subdomain to on-premises or public name servers through a Resolver delegation rule, the NS record is what Route 53 Resolver follows. Treat it like a public delegation. If the delegation uses glue records in the private hosted zone, protect those `A` and `AAAA` records too. They hold the name servers' addresses, and a protection on the NS record doesn't cover them, so a changed glue record sends Resolver to the wrong IP address. See [Resolver delegation rules](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/outbound-delegation-tutorial.html).

A protection covers only the record in the parent zone. It doesn't stop the sub-zone's owner from changing records in the sub-zone or deleting it, which leaves the delegation pointing at name servers that no longer answer. To guard the sub-zone itself, protect its apex `NS` and `SOA` records in the sub-zone. Route 53 still updates the apex records it manages, and a hosted zone that has protections can't be deleted, so deleting the sub-zone then takes the same deliberate extra step. This prevents accidents, not deliberate changes, because anyone who can delete protections in the sub-zone can remove it.

***Key insight:*** *Protect a delegation NS record only where a resolver follows it: public delegations and delegations to external name servers. A private sub-zone hosted in AWS resolves through its VPC association, not through the parent's NS record.*

#### Turn on Change Guardrails for zones where a deleted record or delegation takes services down

[Change Guardrails](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-change-guardrails.html) reject a change request that would take part of a domain offline, whoever sends it: the console, the AWS SDKs, the AWS CLI, or infrastructure as code tools. Rejection is whole-batch, so pipelines must handle it, for example by reordering or splitting deletions, without turning the guardrail off. Three of the four optional guardrails need the Advanced [tier](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-tiers.html), which adds a prorated charge for each zone on it. All four are off until you turn them on, so upgrading a zone alone adds no protection: set the tier and the guardrails in the same infrastructure as code. These four drive the design ([all hosted zone features](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-features.html)):

| Guardrail | Rejects | Tier |
| --- | --- | --- |
| `NS_OCCLUSION_CHECK` | A record hidden under an NS delegation, or a delegation that would hide existing records | Standard and Advanced |
| `ACTIVE_DELEGATION_CHECK` | Deleting an NS delegation that resolvers still use | Advanced |
| `ACTIVE_RECORD_CHECK` | Deleting the last record of a name and type that still receives queries | Advanced |
| `ALIAS_TARGET_CHECK` | Deleting a record that an alias record in the same zone points to | Advanced |

Use Advanced, with these checks on, for public production zones, parents of public delegations, and private zones whose own records are critical. The sub-zones in the hierarchy this page recommends are overlapping private zones, not NS delegations, so the delegation checks don't apply to them. Everywhere else, Standard with `NS_OCCLUSION_CHECK` on costs nothing extra.

Two limits decide what else you need:

* **The activity checks protect only queried records.** `ACTIVE_RECORD_CHECK` and `ACTIVE_DELEGATION_CHECK` allow deleting a rarely queried record, a failover secondary while the primary is healthy, a record reached only through a CNAME, and any record Route 53 has no activity data for. Use [record set protection](#protect-critical-records-from-accidental-change) for those.
* **Anyone who can change a zone's features can turn a guardrail off.** CloudTrail records it, but the control is restricting `route53:UpdateHostedZoneFeatures` and `route53:UpdateHostedZoneTier` to the central DNS admin role, for example with an SCP.

[Change History](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-change-history.html), on for every Advanced zone, shows who changed which records and when without searching CloudTrail. It starts when the zone becomes Advanced, is lost for good when the zone is downgraded or deleted, and keeps a fixed retention window, so export it if you need it longer. It covers records only: CloudTrail remains the audit trail for tier, feature, and VPC association changes ([comparison](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-change-history.html#hosted-zone-change-history-vs-cloudtrail)).

***Key insight:*** *Guardrails do nothing until you turn them on, and the activity-based ones protect only records that receive queries. Protect the rest with record set protection.*

### Domain registration

#### Register domains in a dedicated account and keep them out of the root user email dependency

Where a domain is registered is a decision with an unrecoverable failure mode. If you register a domain with Route 53 and use that domain for the root user email address of the same AWS account, you create a circular dependency. When the account is closed or suspended, Route 53 suspends the domain registration shortly afterward. The suspension stops the domain's name servers from resolving, which stops email delivery for the domain. Without email, you can't complete root user password recovery, so you can't sign in, reopen the account, or reinstate the domain, and the domain is eventually deleted with no remediation path. See [Best practices for Amazon Route 53 domain registration](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-domain-registration.html).

Avoid the dependency in one of two ways:

* **Register the domain in a separate, protected account.** Register domains that serve as root user email domains for other accounts in a dedicated, protected account, so that the registration stays active when a dependent account is closed. The AWS documentation names an Organizations management account as one example, but this guide recommends keeping the management account free of workloads and infrastructure (see [Separate the management account from networking](organizations.md#separate-the-management-account-from-networking)), so a small dedicated account is the better fit. Restrict who can sign in to that account, and protect it with the same controls as the [networking account](organizations.md#establish-the-networking-account-before-any-workload-accounts).
* **Use a root user email address on a domain that isn't registered or hosted in AWS.** This removes the dependency between account status and email delivery.

Keep registration separate from DNS hosting. The registrar account and the account that owns the hosted zone can differ: the zone's name servers are set on the registration, so you can register in the protected account and host the zone in the networking account or a workload account. That keeps the high-value registration in a small, locked-down account while teams manage records where they work. Make the registrar account's own recovery path independent of the domains it registers.

Protect the registration itself:

* **Turn on the transfer lock.** [Locking a domain](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-lock.html) prevents the domain from being transferred to another registrar without an explicit unlock, where the TLD registry supports it.
* **Turn on auto-renew, and monitor it.** Route 53 [emails the registrant contact](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-renew.html) before a domain expires and when a renewal fails, so a failed renewal is only as visible as that mailbox. An expired domain takes down every name under it, so track expiration dates as you would certificate expiry.
* **Use a monitored role mailbox for registrant contacts.** A mailbox tied to one person's account stops receiving verification and renewal notices when that person leaves. Verification emails that go unanswered can suspend a domain.
* **Treat the TLD's registration rules as lead time.** Registries differ in what they require, how long registration and transfer take, and which contacts they verify, so plan a new domain or a TLD change as a project with lead time. See [Domains you can register](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/registrar-tld-list.html) for the current list instead of designing around a fixed set.

This decision belongs in the account boundary planning that precedes the first workload, because the failure is unrecoverable once the account that holds the registration is closed or suspended. Until then, placement is reversible: moving a registration between AWS accounts is a [documented transfer](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/domain-transfer-between-aws-accounts.html).

***Key insight:*** *Register domains in a protected account that no workload account depends on for recovery, and keep root user email off any domain that lives in the account it recovers.*

### IPv6 considerations

#### Configure dual-stack Resolver endpoints from the start

Resolver inbound and outbound endpoints support IPv6 ENI addresses. If your VPCs are dual-stack, configure Resolver endpoints with both IPv4 and IPv6 addresses so IPv6-only workloads can forward and resolve without NAT64. On-premises DNS servers forwarding to AWS inbound endpoints need reachability to the endpoint's IPv6 address if the on-premises network is also dual-stack.

#### Choose dual-stack when you create a Global Resolver

A global resolver uses IPv4 anycast addresses by default, and dual-stack adds IPv6 anycast addresses. If any branch, on-premises, or remote clients use IPv6, choose dual-stack so they can reach the resolver over IPv6 instead of depending on an IPv4 path. Plan IPv6 access sources separately from IPv4 access sources, because they are constrained by their own dimension. See [Global Resolver for clients outside VPCs](#global-resolver-for-clients-outside-vpcs).

#### Include AAAA records alongside A records in private hosted zones

For every internal service running on dual-stack infrastructure, publish both A and AAAA records in the private hosted zone. Applications that prefer IPv6 (or run IPv6-only) will use the AAAA record; IPv4-only consumers use the A record. This is the same principle as dual-stack VPC design: include IPv6 from the start rather than retrofitting later.

## When to use Route 53 Resolver features

Route 53 Resolver is always in use — it's the default resolver in every VPC. The decision is which additional features to enable:

**Private hosted zones** are the right choice when:

* You need internal DNS names for services, databases, or endpoints that should not be resolvable from the public internet
* You need split-horizon DNS (different answers for the same domain depending on whether the query comes from inside or outside AWS). With public DNS fallback on an Advanced zone, the private zone holds only the names that differ inside AWS.

**Advanced hosted zones** are the right choice when:

* Deleting a record or delegation in the zone would take a production service down, and the zone receives regular queries, which the activity-based guardrails depend on
* A private zone overrides a few names of a public domain and VPC clients need the rest answered from public DNS
* You need a record-level history of who changed what without searching CloudTrail

Advanced hosted zones are **not** the right choice when:

* You only need to block records hidden under an NS delegation (`NS_OCCLUSION_CHECK` works on Standard)
* The records to protect are rarely queried, are failover secondaries, or are reached only through a CNAME (use record set protection)

**Resolver endpoints and forwarding rules** are the right choice when:

* On-premises workloads need to resolve AWS private hosted zone names (inbound endpoints)
* AWS workloads need to resolve on-premises domain names (outbound endpoints + forwarding rules)
* You operate in a hybrid environment with any DNS dependency crossing the AWS boundary

**Route 53 Global Resolver** is the right choice when:

* Branch offices, on-premises sites, or remote users need to resolve private hosted zone names without a resolver endpoint in every Region
* You want one anycast address set with multi-Region failover and DNS filtering for clients outside VPCs
* You connect those clients over AWS Cloud WAN and want private-only DNS resolution

Global Resolver is **not** the right choice when:

* The clients are VPC workloads (use the VPC Resolver)
* A site needs conditional forwarding to an existing resolver estate and has no Cloud WAN or anycast need (use Resolver inbound endpoints)
* Clients cannot be authorized by source address, segment, or token (keep them on their existing resolver)

**Private endpoint health checks** are the right choice when:

* Records in a private hosted zone need DNS failover between private endpoints, across Regions, or to on-premises endpoints over Direct Connect or Site-to-Site VPN
* You run a custom CloudWatch alarm and Lambda loop to update records for private targets

Private endpoint health checks are **not** the right choice when:

* The target has a public endpoint (use standard public health checks)
* Failover depends on composite health over several checks (calculated health checks currently can't reference private checks; use a health check based on a CloudWatch alarm)
* Clients resolve the name through DNS servers that Route 53 doesn't answer for (failover records have no effect for them)

**AZ-affinity records** are the right choice when:

* Each Availability Zone has its own endpoint, such as instances or separate load balancers, and clients should reach the one in their own Availability Zone
* Clients resolve the name through VPC Resolver

AZ-affinity records are **not** the right choice when:

* The name points to a single Network Load Balancer (use NLB Availability Zone DNS affinity)
* Clients don't resolve the name through VPC Resolver (they match only the Global record)

**Route 53 Profiles** are the right choice when:

* You operate more than a handful of accounts and need consistent DNS configuration across all of them
* You want new accounts to inherit DNS configuration automatically without custom automation

**More than one Profile per VPC** is the right choice when:

* A separate team, typically security, must own a resource type such as the DNS Firewall rule groups end to end, without permissions on the networking Profile

More than one Profile per VPC is **not** the right choice when:

* You want a Profile per application team (keep one shared Profile with granular IAM permissions; the Profiles-per-VPC quota limits the split)
* The same zone, rule, or DNS Firewall domain would sit in two Profiles (the first matching Profile hides the other)

**DNS Firewall** is the right choice in every VPC — there is no scenario where you should not deploy at least the AWS managed threat domain lists.

## Documentation

### Resolver, Profiles, and Global Resolver

<div class="grid cards" markdown>

*   :material-file-document: **Route 53 Resolver documentation**

    ---

    Complete documentation for Resolver endpoints, forwarding rules, query logging, and DNSSEC validation.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)

*   :material-file-document: **Route 53 Profiles documentation**

    ---

    How to create, share, and manage Profiles for multi-account DNS configuration distribution.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/profiles.html)

*   :material-file-document: **Route 53 Resolver DNS Firewall**

    ---

    Domain-based filtering configuration, managed domain lists, and integration with Firewall Manager.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html)

*   :material-file-document: **Route 53 Global Resolver documentation**

    ---

    Concepts, DNS views, access control, core network endpoints, sharing, and quotas for Global Resolver.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/gr-what-is-global-resolver.html)

</div>

### AZ-affinity routing

<div class="grid cards" markdown>

*   :material-file-document: **AZ-affinity routing**

    ---

    Location types and their fallback order, AZ IDs and Zone Groups, health checks, and considerations such as unsupported location types and testing.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-azaffinity.html)

*   :material-file-document: **Values specific for AZ-affinity records**

    ---

    Record name, type, TTL, location type, and health check values, and the rules they follow across a group of AZ-affinity records.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-azaffinity.html)

</div>

### Record protection, hosted zone tiers, and health checks

<div class="grid cards" markdown>

*   :material-file-document: **Protecting records from changes**

    ---

    How record set protections work, which records to protect, how rejected changes and zone deletion behave, and the permissions that control removal.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/rrset-protection.html)

*   :material-file-document: **AWS::Route53::RecordSetProtection**

    ---

    CloudFormation resource for managing protections, including update ordering, rollback behavior, and importing existing protections.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-route53-recordsetprotection.html)

*   :material-file-document: **Hosted zone tiers**

    ---

    Standard and Advanced tiers, the features each one includes, Change Guardrails, Change History, and what happens to features and history when a zone changes tier.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-tiers.html)

*   :material-file-document: **Public DNS fallback for private hosted zones**

    ---

    How fallback works, the names that never fall back, overlapping zones, interaction with Resolver rules and DNS Firewall, and checking the fallback status.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-public-dns-fallback.html)

*   :material-file-document: **Private endpoint health checks**

    ---

    How private endpoint health checks and health check sources work, Regional and account scope, setup considerations, and what is currently supported.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-private-endpoints.html)

*   :material-file-document: **Health check sources**

    ---

    Network configuration, Availability Zone coverage, immutability, and the service-linked role permission for the sources that private endpoint health checks run from.

    [:octicons-arrow-right-24: Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-check-sources.html)

</div>

### Blog posts and pricing

* [Route 53 blog posts](https://aws.amazon.com/blogs/networking-and-content-delivery/category/networking-content-delivery/amazon-route-53/): Architecture patterns, feature announcements, and implementation guides from the AWS Networking and Content Delivery blog.
* [Route 53 pricing](https://aws.amazon.com/route53/pricing/): Pricing dimensions for hosted zones and the Advanced tier, queries, Profile-VPC associations, health checks, and health check sources.

## Related pages

**Relationship to other Foundation topics:**

* **[Amazon VPC](vpc.md)**: Every VPC gets a Route 53 Resolver automatically. VPC design (number of VPCs, account placement) determines how many private hosted zone associations and Resolver endpoints you need.
* **[AWS Organizations](organizations.md)**: Route 53 Profiles share DNS configuration at the OU level, and an SCP at the OU restricts who can remove record set protections or turn off Change Guardrails. Your OU structure determines how DNS configuration is distributed and where that control applies.

**Relationship to Connectivity topics:**

* **[Hybrid & Multi-Cloud Connectivity](../connectivity/hybrid-multicloud.md)**: Resolver endpoints and forwarding rules are the DNS complement to Direct Connect and VPN — they enable name resolution across the hybrid boundary that the connectivity layer provides at the network level. Private endpoint health checks add DNS failover across that boundary: they check on-premises endpoints over the same paths, so a hybrid path failure also fails the check.

**Relationship to Security topics:**

* **[Outbound Controls](../security/outbound.md)**: DNS Firewall is covered in depth on the Outbound Controls page as the first layer of egress defense. This page covers DNS Firewall from the architecture and deployment perspective; Outbound Controls covers it from the security policy perspective.

**Relationship to Application Networking topics:**

* **[Service to Service](../application-networking/service-to-service.md)**: Private hosted zones and Route 53 alias records are the primary service discovery mechanism covered on that page. DNS architecture decisions directly shape how services find each other.

**Relationship to Observability topics:**

* **[AWS Services Monitoring](../observability/service-monitoring.md)**: Covers the existing Route 53 Resolver and DNS Firewall CloudWatch metrics (including `FirewallRuleGroupQueryVolume`) and dashboards that the DNS metrics-and-alarms guidance on this page builds on.
* **[Internal Traffic Monitoring](../observability/internal-traffic.md)**: Positions DNS query logging and DNS Firewall metrics as the DNS-layer signal alongside VPC, Transit Gateway, and Cloud WAN Flow Logs.
