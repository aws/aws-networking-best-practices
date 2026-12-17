# Outbound Controls

!!! info "Prerequisites"
    This section assumes familiarity with [Amazon VPC](../foundation/vpc.md), [Subnets](../foundation/subnets.md), [Internet Connectivity](../connectivity/internet.md), and [Perimeter Controls](perimeter-inbound.md). Review those topics first if you're new to AWS networking fundamentals.

Outbound controls determine what your workloads are allowed to reach on the internet and how that traffic is filtered before it leaves your environment. The [Internet Connectivity](../connectivity/internet.md) page covers the architectural choice of *where* egress happens (centralized vs. decentralized, IPv4 vs. IPv6). This page focuses on the security question: *what* is allowed out, *how* you enforce that, and *why* defense-in-depth for egress matters as much as it does for ingress.

The core principle is simple: **default-deny outbound, allow by exception**. Most production workloads need to reach a small, well-defined set of external destinations — specific AWS service endpoints, a handful of third-party APIs, OS package repositories. Everything else is unnecessary attack surface. An unrestricted egress path is the most common enabler of data exfiltration, command-and-control callbacks, and supply-chain compromise. Outbound controls exist to close that path.

AWS provides multiple layers for egress filtering, each operating at a different level of the stack. The right approach is not to pick one — it's to layer them so that a gap in one control is caught by the next.

![Outbound control layers showing defense-in-depth pipeline from Workload through Security Group, DNS Firewall, Network Firewall, NAT gateway, to Internet](../assets/security/outbound-layers.png)
/// caption
Outbound control layers — [Drawio Source](../assets/security/outbound-layers.drawio)
///

Each layer adds a distinct capability: security groups enforce port and protocol restrictions at the instance level, DNS Firewall blocks resolution of unauthorized domains before a connection is ever attempted, Network Firewall inspects the actual traffic for protocol violations and known-bad signatures, and the egress path (NAT gateway or egress-only IGW) shapes where traffic exits. Together, they form a pipeline where each layer catches what the previous one cannot.

## Key capabilities

<div class="grid cards" markdown>

*   :material-shield-lock: **Security groups (outbound rules)**

    ---

    First line of egress control. Stateful rules restrict which ports, protocols, and destination CIDRs or prefix lists a workload can reach. Zero cost, applied at the ENI level, evaluated before traffic hits the network.

*   :material-dns: **Route 53 DNS Firewall**

    ---

    Domain-based outbound filtering at the DNS resolution layer. Block or allow by domain name — the cheapest and fastest way to prevent workloads from resolving known-bad or unauthorized destinations. Applies across all VPCs in an account or organization.

*   :material-fire: **AWS Network Firewall (egress rules)**

    ---

    Stateful deep packet inspection for outbound traffic: domain filtering, Suricata-compatible IPS signatures, and protocol-aware rules. For explicit proxy and NAT, create it as a NAT/Proxy firewall; you can't convert an existing firewall, and [other settings](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy-considerations.html) are also fixed at creation. To inspect the internet traffic of every VPC in scope without route changes, use the [automated internet firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall.html) (preview). The heavyweight option for full traffic inspection.

*   :material-lan-connect: **VPC Endpoints (AWS PrivateLink)**

    ---

    Eliminate egress entirely for AWS service traffic. Gateway endpoints for S3 and DynamoDB are free; interface endpoints keep API calls off the NAT path and inside the AWS network. Not a filter — a path removal.

*   :material-shield-account: **AWS Firewall Manager**

    ---

    Centralized policy management for DNS Firewall rules, Network Firewall policies, and security group rules across all accounts in an AWS Organization. The control plane that makes multi-account egress governance practical.

</div>

## Defense-in-depth for egress

The layers above are not alternatives — they're complementary. Each catches a different class of threat, and the cost-to-coverage ratio improves dramatically when you stack them correctly.

### Layer 1: Security groups (free, always-on)

Security group outbound rules are the baseline. Every ENI has them, they cost nothing, and they're evaluated before traffic leaves the instance. The limitation is that they operate on IP addresses and ports, not domain names — and in a world of CDN-fronted services and dynamic IPs, IP-based filtering alone is insufficient for outbound control.

**What security groups catch**: workloads attempting to reach ports or protocols they should never use (SSH out, SMTP out from a web server, arbitrary high ports). They also restrict lateral movement when combined with inbound rules on other security groups.

**What security groups miss**: a compromised workload reaching a C2 server on port 443 — the same port your legitimate HTTPS traffic uses. Security groups cannot distinguish between `api.legitimate-vendor.com` and `evil-c2.attacker.com` when both resolve to different IPs on port 443.

### Layer 2: Route 53 DNS Firewall (low cost, high coverage)

DNS Firewall operates at the resolution layer: it intercepts DNS queries from your VPC's Route 53 Resolver and evaluates them against domain lists before returning an answer. If a domain is blocked, the workload never gets an IP address to connect to — the connection is prevented before it starts.

This is the single highest-value egress control for the cost. DNS Firewall pricing is based on queries processed (fractions of a cent per million queries), making it orders of magnitude cheaper than inspecting the actual traffic. It catches the vast majority of data exfiltration and C2 patterns because attackers need DNS resolution to reach their infrastructure.

**What DNS Firewall catches**: resolution of known-malicious domains, DNS tunneling (via managed threat intelligence domain lists), resolution of any domain not on your allow list (when running in allow-list mode).

**What DNS Firewall misses**: traffic to hardcoded IPs (no DNS resolution involved), DNS-over-HTTPS that bypasses the VPC resolver, and legitimate domains used as exfiltration channels (for example, uploading data to an attacker-controlled S3 bucket via the legitimate `s3.amazonaws.com` endpoint).

***Key insight:*** *DNS Firewall is the first egress control you should deploy in every VPC — it covers the widest threat surface at the lowest cost, and it works regardless of whether your egress is centralized or decentralized.*

### Layer 3: AWS Network Firewall (full inspection)

Network Firewall sits in the data path and inspects actual traffic. It can filter by domain name (matching the SNI field in TLS ClientHello or the Host header in HTTP), apply Suricata-compatible IPS signatures to detect known-bad patterns, and enforce protocol compliance. This is the layer that catches what DNS Firewall cannot: hardcoded-IP connections, protocol-level anomalies, and traffic patterns that only become visible in the packet stream.

**What Network Firewall catches**: outbound connections to IPs with no DNS resolution, unauthorized domains over TLS (via SNI inspection), unauthorized domains over non-TLS protocols such as SFTP and SSH (with resolved IP validation and resolved-domain rules), protocol violations, known exploit signatures, and traffic that matches behavioral IPS rules.

**What Network Firewall costs**: endpoint hourly charges plus per-GB traffic processing. For a centralized egress VPC processing terabytes of outbound traffic, Network Firewall costs are significant. This is why DNS Firewall as a first layer matters — it reduces the volume of traffic that needs full inspection by blocking unauthorized destinations before they generate any traffic.

**Which workloads a rule applies to**: rules can be scoped by source workload as well as by destination. For Amazon ECS and Amazon EKS, container associations keep a rule's source IP set aligned with the running tasks and pods, so workloads that share a VPC can have different egress policies (see [Scope egress rules to container workloads](#scope-egress-rules-to-container-workloads)).

### Layer 4: VPC Endpoints (path elimination)

VPC endpoints don't filter traffic — they remove it from the egress path entirely. Traffic to S3, DynamoDB, and other AWS services via VPC endpoints never traverses a NAT gateway, never hits Network Firewall egress rules, and never leaves the AWS network. This reduces cost (no NAT processing charges), reduces attack surface (no internet path to intercept), and reduces the volume of traffic your inspection layers need to handle.

***Key insight:*** *The most secure outbound traffic is traffic that never reaches the internet. Deploy VPC endpoints for every AWS service your workloads use before tuning your egress filters.*

## Best Practices

### Domain-based filtering

#### Prefer domain-based filtering over IP-based filtering for outbound controls

IP addresses are unstable identifiers for internet destinations: CDNs rotate them, SaaS providers share them across tenants, and cloud services draw them from dynamic pools. An IP allow list needs constant maintenance and breaks silently when a provider changes its infrastructure. **Domain names are the stable identifier**.

Filter domains at two layers. DNS Firewall is the primary filter: it blocks at resolution time, the cheapest and earliest point. Network Firewall is the backstop in the data path: it matches the SNI in TLS or the Host header in HTTP, so it catches clients that skip DNS and connect to a hardcoded IP. [Resolved IP validation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/route53-resolved-ip-validation.html) closes the remaining gap in that backstop. Network Firewall checks that each connection's destination IP was returned by Route 53 Resolver in your VPCs, so a client can't send an allowed SNI or Host header to a different IP. Pair it with resolved-domain rules to filter domains over non-TLS protocols such as SFTP and SSH, and [roll it out in alert mode](#roll-out-resolved-ip-validation-in-alert-mode) before you enforce it.

On a NAT/Proxy firewall, the proxy resolves each destination instead of the client, and that query passes through the firewall too. Under a default-drop policy, allow each domain with two accept rules: a DNS rule, so the proxy can resolve the domain and open the `CONNECT` tunnel, and a TLS SNI rule, so a client can't open a tunnel to an allowed domain and then switch to a different SNI inside it. Expect a lag when you block a domain: the proxy caches DNS answers, so a new drop rule applies only once the cached entry expires.

| Filtering approach | Strengths | Weaknesses |
| --- | --- | --- |
| **IP-based (security groups, NACLs)** | Zero cost, always available, no additional service needed | IPs change, CDNs share IPs, impossible to maintain for SaaS destinations |
| **Domain-based at DNS (DNS Firewall)** | Low cost, prevents connection before it starts, covers all protocols | Bypassed by hardcoded IPs, DNS-over-HTTPS, or IP-literal URLs |
| **Domain-based in the data path (Network Firewall, routed or NAT/Proxy)** | Catches connections regardless of how the IP was resolved; with resolved IP validation, covers non-TLS protocols and resists SNI spoofing | Adds inspection cost; URL paths need [TLS inspection](#decrypt-only-the-flows-that-need-content-inspection); NAT/Proxy needs client proxy settings; resolved IP validation needs a dedicated DNS Firewall rule group and zone-aligned routing (see [Roll out resolved IP validation in alert mode](#roll-out-resolved-ip-validation-in-alert-mode)) |

#### Make egress default-deny with a domain allow-list

Make egress default-deny and allow only the domains that workloads need. A list of known-good domains is achievable and changes slowly. A list of every bad destination is not, and a block list leaves exfiltration to arbitrary new hosts open. Network Firewall domain filtering supplies the enforcement point, but it becomes a default-deny control only when the policy is built the following way. The steps describe a Next Generation policy first, because AWS recommends it for new firewalls, and then the Classic strict-order equivalent for existing firewalls.

1. **Choose the policy type and the default action.**
   * **Next Generation policy:** the firewall engine is drop by default, so traffic that no allow rule matches is dropped and the [firewall default action](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-default-action.html) stays at Drop. Write allow rules for the domains and let the default action handle the rest.
   * **Classic policy:** use strict rule order, with Drop established plus Alert established as the default for domain-list allow-lists, which the [documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-rule-evaluation-order.html) recommends for strict-order domain list rule groups. Pair each drop action with the matching alert action, because the console doesn't allow mixing the established variants with the Application variants, and without the alert action default drops aren't logged. Use the Application drop established (server-directed only) variant instead when workloads use server-first protocols such as SSH, SMTP, or FTP banners, or when application-layer rules match data that spans several packets, because it holds the decision until the TLS SNI or HTTP Host header arrives.
   * **Don't use Drop all.** It drops the TCP handshake before the SNI arrives, so no domain allow rule ever matches and allowed domains time out.
   * **Plan for UDP and ICMP traffic.** Every established-only default drops UDP and ICMP regardless of direction, because there is no established state for the domain rules to wait on. NTP, DNS to resolvers other than Route 53 Resolver, and QUIC need explicit pass rules or a deliberate block. This is the first thing that breaks after go-live.
2. **Allow the required domains on both `tls.sni` and `http.host`, and build the first list from observed traffic.** [Traffic analysis mode](https://docs.aws.amazon.com/network-firewall/latest/developerguide/reporting.html) reports HTTP and HTTPS domains only. Collection starts when you enable it, the documentation suggests waiting 30 days for a full report, and you can generate one report per traffic type per 30 days, so put that cadence in the rollout plan. Take non-HTTP egress such as SSH, SFTP, and SMTP from VPC Flow Logs, and the DNS side from [Build the allow list with an Automated Allowlist rule](#build-the-allow-list-with-an-automated-allowlist-rule). Review the observed domains against what each team says it needs, because the observed list includes whatever an existing compromise already contacts.
3. **Run the alert default first, then add the drop.** In a default-deny design the allow rules aren't the ones to observe. The blocking rule is the default action, so run the policy with the alert default action (Alert in a Next Generation policy, or the alert variant in a Classic policy) and no drop default, review what it would drop, and then add the drop. For a new or migrated Next Generation policy, monitor mode is the whole-policy alternative. See [Roll out new blocking rules in a non-enforcing action first](#roll-out-new-blocking-rules-in-a-non-enforcing-action-first).
4. **Add resolved IP validation with resolved-domain rules.** An allowed name in the SNI doesn't guarantee that the client connects to that name's address. [Resolved IP validation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/route53-resolved-ip-validation.html) checks that Route 53 Resolver returned the destination IP address, and it works without TLS inspection. Validation is scoped to the Availability Zone, and only a firewall attached natively to a transit gateway carries the client's zone, so a centralized design needs that attachment type or a distributed firewall in each VPC. In other centralized designs, confirm that `DnsAzUnavailableFlows` stays at zero in alert mode before you enforce, because flows that reach the firewall from another zone can't be validated. See [Roll out resolved IP validation in alert mode](#roll-out-resolved-ip-validation-in-alert-mode).
5. **Keep DNS Firewall as the first and cheapest layer, but never the only one**, as described in [Use DNS Firewall in allow-list mode for sensitive workloads](#use-dns-firewall-in-allow-list-mode-for-sensitive-workloads).
6. **Add content inspection only where a requirement calls for it.** Allow-listing is the primary control and TLS inspection is an addition to it. See [Default to domain allow-listing without decryption](#default-to-domain-allow-listing-without-decryption) and [Decrypt only the flows that need content inspection](#decrypt-only-the-flows-that-need-content-inspection), and use VPC endpoints and data perimeters for AWS service traffic.

| Alternative | Why it isn't the default |
| --- | --- |
| **Block list of known-bad domains** | Can't keep up with new destinations, and leaves exfiltration to arbitrary hosts open |
| **DNS Firewall only** | Cheap and broad, but clients with hardcoded IP addresses or DNS over HTTPS bypass it |
| **SNI-only allow-listing** | A client can send an allowed name in the SNI and connect to a different address; resolved IP validation closes this without decryption |
| **Content inspection as the primary control** | Network Firewall has no classifier-based data loss prevention, so content rules add to the allow-list rather than replace it (see [Default to domain allow-listing without decryption](#default-to-domain-allow-listing-without-decryption)) |
| **Drop all as the default action** | Drops the handshake before the SNI arrives, so allow rules never match |

Both address families need the same policy. The domain rules match on names and apply to IPv4 and IPv6 traffic alike, but a centralized NAT/Proxy design uses IPv4 NAT, so confirm that IPv6 traffic reaches a firewall endpoint too (see [Understand that there is no managed NAT66](#understand-that-there-is-no-managed-nat66)).

***Key insight:*** *Destination allow-listing with a default-deny policy is the primary egress control. DNS Firewall, resolved IP validation, and selective content inspection each cover a gap that the allow-list leaves, and none of them replaces it.*

#### Roll out resolved IP validation in alert mode

When enforced, resolved IP validation blocks connections to any IP address that Route 53 Resolver didn't return, including legitimate ones. Check these before you enforce it:

* **Dedicated rule group** — use an empty DNS Firewall rule group associated only with the VPCs behind this firewall. Associated VPCs share one pool of resolutions, so an organization-wide [Firewall Manager](#use-aws-firewall-manager-for-cross-account-dns-firewall-rules) rule group widens what the firewall accepts.
* **Alert first** — run in `ALERT` until `DnsUnresolvedFlows` settles (typically about 24 hours, while client DNS caches refresh), then switch to `DROP` or `REJECT`.
* **Clients that resolve elsewhere** — custom DNS servers, DNS-over-HTTPS, and hardcoded IPs fail validation; exempt legitimate cases with the bypass or source ranges.
* **Availability Zones** — keep traffic on the firewall endpoint in its own zone, or use a transit gateway-attached firewall. Confirm `DnsAzUnavailableFlows` is zero before adding resolved-domain rules: in unsupported zones they drop all the traffic they inspect.

The feature has no additional charge, is available in commercial Regions that offer both Network Firewall and DNS Firewall, and works regardless of IP version. The same alert-first discipline applies to every new blocking rule; see [Roll out new blocking rules in a non-enforcing action first](#roll-out-new-blocking-rules-in-a-non-enforcing-action-first).

#### Use DNS Firewall in allow-list mode for sensitive workloads

For workloads that handle sensitive data or operate in regulated environments, configure DNS Firewall with an explicit allow list of permitted domains and block everything else. This inverts the default: instead of blocking known-bad domains (which requires keeping up with threat intelligence), you permit only known-good domains and deny the rest.

Allow-list mode is operationally heavier — every new external dependency requires a rule update — but it eliminates entire categories of exfiltration risk. Pair it with a self-service process for application teams to request domain additions through your change management system.

#### Build the allow list with an Automated Allowlist rule

If you do not know in advance every domain your workloads need, let DNS Firewall build the first version of the allow list. An [Automated Allowlist rule](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/firewall-advanced-automated-allowlists.html) is a DNS Firewall Advanced rule with the `ALLOW` action. DNS Firewall reads the queries from every VPC that its rule group is associated with, including VPCs that use the rule group through Amazon Route 53 Profiles (Profiles) or that receive it through Firewall Manager or AWS Resource Access Manager (AWS RAM). It lists the domains those VPCs queried during a look-back period you choose, from 1 hour to 1 week, as observed domains. You review them and add the ones you want to the rule's domain list. The rule applies to all DNS query types, so AAAA queries from dual-stack workloads feed the observed list and are covered by the allow list, as A queries are.

The rule requires the DNS Firewall Advanced tier, which is [billed](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/firewall-advanced-automated-allowlists.html#firewall-advanced-automated-allowlists-pricing) as DNS Firewall Advanced rules (see [Amazon Route 53 pricing](https://aws.amazon.com/route53/pricing/)). It is [not available](https://aws.amazon.com/about-aws/whats-new/2026/11/route-53-dns-firewall-auto-allowlists/) in AWS GovCloud (US) or the China Regions. If you cannot use it, keep a manually maintained allow list, and check current Region availability before you plan around it.

Lay out the rule group in this order, using the priority numbers (lowest runs first):

1. Optionally, rules that block known threats, so that approving an observed domain cannot override a threat block. In the same rule group, give them lower priority numbers than the Automated Allowlist rule. When they are in another rule group, associate that group with your VPCs at a lower priority number than the Automated Allowlist rule's group.
2. The Automated Allowlist rule.
3. A rule that blocks all other domains, using a domain list that contains the wildcard `*`, with a higher priority number than the Automated Allowlist rule.

Keep these points in mind:

* **Add the block-all rule last.** Without it, nothing is enforced, and nothing new is flagged for review. DNS Firewall adds a domain to the observed list only when a rule blocks a query for it, and that includes threat-blocking rules in other rule groups. Add the block-all rule after you review the observed domains, add the ones your workloads need and check the redirection targets. Allowing a domain can take up to about an hour to take effect, so a block-all rule added before the list is complete blocks legitimate traffic.
* **Set the look-back period to cover your normal activity.** You can't change it after you create the rule, so changing it means deleting and recreating the rule. Choose a period long enough to include periodic jobs, such as weekly batch runs.
* **Review the observed domains soon after you create the rule.** Domains from the look-back period that your VPCs keep querying and that no rule blocks move to `ALLOWED` within about a day.
* **Enable Resolver query logging before you start.** The observed list shows the names your VPCs queried, not the targets in the answers, such as CNAME targets. The [query logs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logs.html) are the only place to find them, and they contain only queries made after you configure logging. For VPCs in other accounts, the answers are in the query logging configuration that those VPCs use. Before you add the block-all rule, check the logs and add the targets, or a wildcard domain that covers them. Otherwise queries for those domains are blocked.
* **Review again when VPCs or accounts join.** The first observed list reflects only the VPCs associated when you create the rule. A VPC associated later has no look-back history, and DNS Firewall adds only the domains it queries after the association. Firewall Manager associates new VPCs and accounts automatically, so a new VPC can enter the block-all rule with dependencies the list does not cover, and its queries are blocked. Review the observed domains whenever new VPCs or accounts join the policy scope.
* **Treat approval as a review step.** Only the owner of the rule group can view the observed domains. For a shared rule group, DNS Firewall combines the traffic from all VPCs and does not show which VPC or account queried a domain. In a multi-account model, the central team therefore approves domains without knowing which workload needs them: an approval can widen egress for every account, and a rejection can break a single account. Observed domains can also include domains that another rule blocked. Tie each approval to the application-team request process described in allow-list mode above, and approve each domain deliberately.
* **Keep a copy of the list outside the rule.** Deleting the rule also deletes its domain list, and a new rule starts with a new list and none of the previous rule's observed or rejected domains. The only way to seed a new rule is a one-time import when you create it, and the source must be a completed, Regional domain list that you own. It cannot be the rule's own list, an AWS managed domain list, or another Automated Allowlist list. To keep approved domains in code, maintain a customer-owned domain list and mirror each approval into it.
* **Plan around the rule's limits.** A rule group can hold one Automated Allowlist rule, and the rule is Regional. Each rule keeps a bounded number of domains per status (observed, allowed, rejected). When a status is full, DNS Firewall stops adding domains to it, so the observed list and the Analysis view can omit domains that your workloads still query, and a block-all rule built from that incomplete list blocks them. Compare the list with the Resolver query logs before you add the block-all rule. The rule's domain list also counts toward your account's domain list and domain quotas. See the current [DNS Firewall quotas](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html#limits-api-entities-resolver-dns-firewall).

#### Deploy managed domain lists for threat intelligence

AWS provides [managed domain lists](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-managed-domain-lists.html) for DNS Firewall that cover known malware domains, botnet C2 infrastructure, and newly observed domains. Enable these as a baseline block list in every VPC, even when you also run allow-list mode on specific workloads. The managed lists are updated by AWS threat intelligence and require no maintenance from your team.

### TLS inspection for egress

Network Firewall filters egress on the TLS SNI without decrypting it, so destination allow-listing works on encrypted traffic as it is. TLS inspection adds visibility into HTTP headers, full URLs, and payload content for the flows that need it. It is an addition to allow-listing, not a prerequisite for it, and turning it on for all outbound traffic brings a client trust-store rollout and broken connections for workloads that only needed domain filtering.

#### Default to domain allow-listing without decryption

Network Firewall filters on the TLS SNI without decrypting the connection, so a default-deny policy that allows named domains works on encrypted traffic as it is. Destination allow-listing with default-deny is the primary egress control, and it covers most egress requirements. Pair it with [DNS Firewall](#use-dns-firewall-in-allow-list-mode-for-sensitive-workloads) and [resolved IP validation](#roll-out-resolved-ip-validation-in-alert-mode), so that a client can't send an allowed SNI to an unapproved IP address.

Don't treat content inspection as the main egress control. Network Firewall has no classifier-based data loss prevention. Suricata content rules match patterns, not data types. The layered controls available are default-deny allow-listing, resolved IP validation, selective TLS inspection with Suricata content rules, DNS Firewall, and [data perimeters](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html) for AWS service traffic. A design that relies on payload matching, or on SNI allow-listing without resolved IP validation, is missing parts of this layering.

#### Decrypt only the flows that need content inspection

Enable egress TLS inspection only when a regulatory or security requirement means the firewall must see inside the encrypted traffic. Scope the [TLS inspection configuration](https://docs.aws.amazon.com/network-firewall/latest/developerguide/creating-tls-configuration.html) to the source address ranges of the workloads that carry those flows and to the destination ports in use, usually TCP 443. Scope entries are address ranges, so list the IPv6 prefixes of those workloads as well as the IPv4 prefixes: an IPv4-only scope silently leaves IPv6 egress from dual-stack workloads outside the decryption scope. The scope covers TCP only and QUIC over UDP isn't inspected, so block UDP 443 for in-scope sources so that clients fall back to TCP, because an in-scope workload that uses QUIC bypasses decryption entirely.

The narrowest scope is by domain, and it is available on a NAT/Proxy firewall in explicit proxy mode. A [scope can match domains](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_ServerCertificateScope.html) by the host name in the client's HTTP CONNECT request and set its decryption action to decrypt or bypass, so you decrypt only the domains that need content inspection. Domain matching applies only to proxy mode firewalls, and traffic that reaches a firewall by other paths is scoped by source, destination, and port as above.

Don't use a catch-all scope of any source and any destination. A catch-all extends the trust-store distribution and the breakage risk to every workload, including those that only need domain filtering. The firewall also drops non-TLS traffic that matches the scope, so a scope that includes a plain HTTP port breaks that traffic.

#### Plan the trust, rule, and breakage impact before you enable TLS inspection

Most of these items are failure modes that appear only after inspection is on, and one is a charge:

* **Certificate and trust.** Outbound inspection needs a CA certificate and private key imported into AWS Certificate Manager, and every client in scope must trust that CA. Decide who issues the CA, how every client class receives it, and how it rotates, because the choice is hard to change after rollout. See the [certificate requirements](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-certificate-requirements.html).
* **Rule writing.** After decryption, the `tls.sni` keyword still matches, but the other TLS keywords no longer match in-scope traffic. Write content rules against the inner protocol, such as an HTTP header. See the [TLS inspection considerations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-considerations.html).
* **Unsupported traffic.** Traffic that uses Encrypted Client Hello isn't supported, and the firewall resets connections whose ClientHello carries no server name. Keep the workloads that use them out of scope. See the [TLS inspection considerations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-considerations.html) for the full set of traffic that the firewall drops or doesn't decrypt.
* **Change window.** Adding a TLS inspection configuration to a firewall drops the matching in-flight connections, so schedule the change.
* **Latency and charges.** Decryption adds latency to each new connection. TLS inspection adds an hourly Advanced Inspection charge per Availability Zone on the firewalls that use it, on top of standard endpoint hours and data processing (see [Network Firewall pricing](https://aws.amazon.com/network-firewall/pricing/)). The charge follows which firewalls have inspection enabled, not how much traffic is in scope, so enable it only on the firewalls whose traffic needs it. Test latency against your workloads before you enable it.

For a step-by-step walkthrough, see [TLS inspection configuration for encrypted egress traffic and AWS Network Firewall](https://aws.amazon.com/blogs/security/tls-inspection-configuration-for-encrypted-egress-traffic-and-aws-network-firewall).

***Key insight:*** *Allow-list destinations first and decrypt second. Decrypt only the flows that have a stated reason to be inspected, and scope the configuration to exactly those flows.*

### TLS inspection certificates

Egress TLS inspection depends on a certificate design that is hard to change after rollout. Network Firewall terminates the client's TLS connection, inspects the decrypted traffic, and re-encrypts it with a certificate that it generates from your CA certificate, so every client in scope must trust that CA. Settle first whether you need decryption at all (see [Default to domain allow-listing without decryption](#default-to-domain-allow-listing-without-decryption)).

#### Design the TLS inspection certificates

For outbound inspection, import a CA certificate with its private key and chain into AWS Certificate Manager (ACM), and reference the ACM certificate from the TLS inspection configuration. ACM can't generate an intermediate CA, and the configuration accepts only ACM certificate ARNs, so a subordinate CA from AWS Private Certificate Authority has to be signed outside ACM and then imported. Four decisions follow, and each is expensive to reverse:

| Decision | Recommended default | What breaks otherwise |
| --- | --- | --- |
| **Who issues the signing certificate** | A subordinate CA of the organization's existing private CA, dedicated to the firewall, with a path length that stops it from issuing further CAs | A separate root requires distributing a new root to every client. A CA shared with other uses means that revoking it for the firewall also revokes those uses |
| **Where the CA lives** | One imported certificate per Region that runs a firewall, owned by the security or networking account that owns the firewall | ACM certificates are Regional, so a Region without its own imported certificate can't inspect |
| **Who can import and associate it** | A small set of roles in that account, with changes made through the same pipeline as firewall policy | The signing key can mint a certificate for any site that your clients trust, so a leaked key lets an attacker impersonate any destination to those clients |
| **How clients trust it** | Distribute the CA to every client class before you enable inspection (see [Distribute trust to every workload class](#distribute-trust-to-every-workload-class-before-you-enable-inspection)) | Clients that don't trust the CA reject the firewall's certificate |

Network Firewall verifies the destination server's certificate against public, well-known roots. It doesn't support destinations whose certificates are signed by a private CA, so keep traffic to internal TLS services that use a private CA out of the inspection scope. Optionally, turn on revocation checking for outbound inspection, so that the firewall checks the revocation status of the server's certificate on behalf of clients. It adds latency when a client first connects to a new domain. In a Next Generation policy, a Drop or Reject action for revoked or unknown certificates still applies in monitor mode, so set the action to Pass if monitor mode must not block anything.

The certificate requirements also shape the choice of CA:

* **ACM doesn't renew imported certificates.** Rotation is entirely yours (see [Rotate and monitor the CA certificate](#rotate-and-monitor-the-ca-certificate)).
* **ECC-based CA certificates** need `digitalSignature` in the key usage extension.
* **Cross-signed root certificates aren't supported.**
* **The imported chain must include every intermediate certificate, in order.**

See the [certificate requirements](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-certificate-requirements.html) and the [considerations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-considerations.html).

#### Distribute trust to every workload class before you enable inspection

List each class of workload that sends in-scope traffic and decide how it receives the CA before you add the TLS inspection configuration to the firewall. A class without the CA fails every in-scope connection, and adding the configuration drops matching connections that are already open.

* **Instances** use the operating system trust store, which the image pipeline or the configuration management tool can update.
* **Containers** use the trust store in the image or a mounted bundle. Bake the CA into base images, so new tasks and pods trust it from the first connection.
* **Serverless functions in a VPC** use the runtime's bundle, so they need the CA added through the function package, a layer, or an environment variable that points to a bundle.
* **Third-party agents and language runtimes** often carry their own trust store, such as a Java keystore, a Python or Node bundle, or an agent-specific file, so updating the operating system doesn't reach them. Inventory these first, because they often fail with a generic handshake error that doesn't name the CA.

Check trust on a canary workload per class with inspection in scope for that class only, then widen the scope. Keep clients that pin certificates or use mutual TLS out of scope unless testing shows they work, because the firewall presents its own certificate to the client and doesn't pass a client certificate on to the destination.

#### Put workloads that can't be inspected in their own subnets

Keep the scope as narrow as the requirement allows (see [Decrypt only the flows that need content inspection](#decrypt-only-the-flows-that-need-content-inspection)), and place workloads that can't be inspected in address ranges that the scope doesn't include. On a NAT/Proxy firewall in explicit proxy mode, you can also exclude destinations with a domain match scope whose decryption action is bypass. Pinned clients, mutual TLS clients that fail testing, and workloads that use Encrypted Client Hello belong in their own subnets, so that excluding them is a routing and addressing decision instead of a per-workload exception.

#### Rotate and monitor the CA certificate

An expired or deleted certificate that is associated with the configuration causes client-side errors for all in-scope traffic, and ACM doesn't renew imported certificates, so monitor the expiry of the CA certificate yourself. Route ACM's expiry events for imported certificates to the team that owns the firewall, and treat the CA like any other production PKI dependency. Plan rotation as a two-phase change: distribute the new CA to every trust store first, and associate the new certificate with the firewall only after clients trust both. Choose a validity period longer than the time it takes to reach your slowest client class, because that class sets the safe rotation window.

#### Decide logging, retention, and cost with the security team

Decrypted traffic makes URLs, headers, and other request details visible in firewall logs. Decide with the security team which log types and alerting rules to enable, how long to retain the logs, and who can read them, because query strings and headers can contain tokens and personal data. Encrypt the log destinations and restrict access to them. Enable [TLS logging](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-logging.html) as well, because it records why the firewall reset a connection and which servers fail revocation checks. A client that doesn't trust the CA rejects the handshake on its own side, so use the canary workloads and client-side errors to find those clients. TLS inspection also publishes separate CloudWatch metrics, and the standard stateful traffic metrics don't reflect decrypted traffic, so build alarms on the TLS metrics.

The Advanced Inspection charge follows the firewalls that have inspection enabled, as described in [Plan the trust, rule, and breakage impact before you enable TLS inspection](#plan-the-trust-rule-and-breakage-impact-before-you-enable-tls-inspection). Count it against the number of Availability Zones that run an inspecting firewall.

TLS inspection also works with [Next Generation policies](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-policy-v2.html), which support session holding only, whereas session holding is optional and off by default in a Classic policy. Account for that difference if you migrate a firewall between policy types.

***Key insight:*** *The CA, its trust distribution, and its rotation are the parts of TLS inspection that you can't undo after rollout. Decide them before the first workload goes in scope.*

### Workload-aware egress

A CIDR says where traffic came from, not which workload sent it. A rule that allows `api.payments.example.com` for a VPC CIDR allows it for every workload in that VPC. Network Firewall can match on the sending workload instead; which source to use depends on what separates the workload from its neighbors and how egress reaches the firewall.

#### Match egress on resource context behind a transit gateway

When the workload has its own VPC, subnet, or security group and a transit gateway-attached firewall inspects egress, match on resource context. A [context-aware rule](https://docs.aws.amazon.com/network-firewall/latest/developerguide/context-aware-rules.html) names the sending VPC, subnet, security group, or transit gateway attachment, so the allow list follows the workload instead of its CIDR. Match on source context only. The firewall learns destination context from the return packet, and on egress that packet comes back through the NAT gateway, so the destination context is the egress VPC, not the internet host ([Network Firewall context-aware rules blog post](https://aws.amazon.com/blogs/security/introducing-context-aware-rules-for-aws-network-firewall/)).

Pair the source context with [domain-based rules](#prefer-domain-based-filtering-over-ip-based-filtering-for-outbound-controls) for the destination. Per-VPC firewalls and Cloud WAN service insertion don't receive resource context. For the failure modes, see [Write firewall rules against resource context on Transit Gateway network function attachments](perimeter-inbound.md#write-firewall-rules-against-resource-context-on-transit-gateway-network-function-attachments).

#### Scope egress rules to container workloads

When workloads share a VPC, subnet, and security group, as Amazon ECS tasks and Amazon EKS pods usually do, use a container association. Task and pod IP addresses change too fast for a static IP set. A container association tracks the running tasks and pods as a dynamic source IP set that a stateful rule matches on, so only the payments workloads reach the payment provider's domain, even though they share the VPC and egress path with everything else. Choose the workloads with attribute filters: Kubernetes namespaces and labels for Amazon EKS, container-instance attributes for Amazon ECS. A wildcard groups related variants (`app=payments-*` covers `payments-api` and `payments-worker`); keep patterns narrow, because a broad wildcard also picks up future workloads whose names match. When one of these constraints isn't met, the rule never matches and nothing reports an error:

* **Amazon EKS:** disable source NAT on the VPC CNI, or the firewall sees the node IP instead of the pod IP. To confirm it's off in an IPv4 cluster, read the egress records on the node's network interface in a flow log with [Amazon EKS fields](../observability/internal-traffic.md#add-amazon-ecs-and-amazon-eks-fields-in-vpcs-that-run-containers): traffic leaving the VPC should name the pod, not show the node address and `-`. NAT gateway records read `-` either way. In IPv6 clusters, pod traffic to IPv6 destinations keeps the pod's IPv6 address, but pod traffic to IPv4 destinations always leaves through the node's IPv4 address and reads `-` in the flow log, so scope that traffic at the node or subnet level.
* **Amazon ECS:** tasks must use `awsvpc` network mode. Attribute filters work only on Amazon EC2 container instances; Fargate tasks have no attributes, so track them with an unfiltered association.
* **Rule groups:** a rule group references either container associations or regular IP sets and prefix lists, never both.
* **Multi-account and multi-Region:** an association tracks clusters only in its own account and Region. For centralized egress, create one in each workload account and Region and share it to the networking account through AWS RAM.

#### Combine resource context and container associations on a shared firewall

On a transit gateway-attached firewall that inspects egress for both clusters and other workloads, scope instances and whole VPCs with resource context, and pods and tasks inside shared cluster VPCs with container associations, each in its own rule group in the same policy. Resource context also covers the traffic a container association can't see: pod traffic that leaves through the node's address, such as IPv6 pods reaching IPv4 destinations, can still be scoped by the node's subnet or security group.

### Egress with NAT/Proxy and automated internet firewalls

These practices apply after you choose which firewall owns each egress flow (see [Choose the firewall capability and the attachment point as separate decisions](perimeter-inbound.md#choose-the-firewall-capability-and-the-attachment-point-as-separate-decisions) and [Give each traffic flow exactly one owning firewall](perimeter-inbound.md#give-each-traffic-flow-exactly-one-owning-firewall)).

#### Keep proxied and non-proxied egress on one NAT/Proxy firewall

A NAT/Proxy firewall also inspects traffic that isn't sent to the proxy. Traffic that your route tables send to its firewall endpoint is [inspected like routed traffic](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy-how-it-works.html). With **Enable NAT on non-proxy traffic** turned on (the default), that traffic also leaves through the firewall's NAT gateways. Send non-HTTP egress to the same firewall instead of a separate routed firewall, so one policy and one set of egress addresses cover both paths.

You set **Enable NAT on non-proxy traffic** when you create the firewall, together with the VPC, the NAT connectivity type and addresses, and the custom hostname and certificate (see the Network Firewall card in [Key capabilities](#key-capabilities)). Turn it off only when another device in your VPC must translate non-proxy traffic; the firewall then returns that traffic to your route tables without translation. If the firewall serves VPCs in other accounts through endpoint associations, plan TLS inspection before you create those associations, because a firewall [can't have both](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-and-firewall-endpoints-considerations.html) a TLS inspection configuration and an endpoint association in another account.

#### Allowlist the egress addresses of every Availability Zone the firewall runs in

A NAT/Proxy firewall has one NAT gateway in each Availability Zone, and traffic leaves through the NAT gateway in the client's Availability Zone. The proxy hostname resolves only to the firewall endpoint in the client's own Availability Zone, with [no failover](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy-considerations.html), so a partner that allowlists one zone's addresses breaks clients in the other zones. Give partners the addresses of every Availability Zone the firewall runs in. [Adding an Availability Zone](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy-nat-gateways.html) creates a new NAT gateway with new addresses, so update partner allowlists before you add one.

The automated internet firewall uses [separate NAT addresses for each VPC](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall-how-it-works.html#internet-gateway-firewall-nat-outbound). If destinations allowlist your addresses, use an IPAM policy to allocate them from one contiguous block that you can publish once.

#### Use the automated internet firewall when VPC owners must not be able to bypass egress inspection

The [automated internet firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall-how-it-works.html) (preview) inspects internet traffic inline at the internet gateway of every VPC in scope, so route changes inside a VPC can't send egress around it, and new VPCs in scope are covered automatically. It translates outbound IPv4 traffic after inspection for subnets with outbound-only or flexible connectivity, so those subnets don't need their own NAT gateways.

* **It inspects only traffic that crosses an in-scope internet gateway.** Egress that leaves through a central egress VPC is inspected at that VPC's internet gateway. If a NAT/Proxy firewall in the egress VPC already owns that traffic, leave the egress VPC out of the deployment's scope so the flow keeps one owner.
* **IPv6 is inspected but not translated.** In preview it doesn't perform NAT64, so IPv6-only workloads that reach IPv4 destinations still need a NAT gateway.
* **It doesn't replace DNS Firewall.** Keep DNS Firewall as the first layer (see [Deploy DNS Firewall before Network Firewall](#deploy-dns-firewall-before-network-firewall)).

#### Add a NAT/Proxy firewall or the automated internet firewall beside an existing design one flow at a time

When you add either option to an environment that already runs routed firewalls, move only the internet egress flows to it and leave east-west and hybrid flows on the routed firewall that owns them.

* **Share the new egress addresses before cutover.** The NAT gateway addresses are fixed when you create the firewall, so you can give them to partners before any traffic moves.
* **Move a flow's route and remove the old firewall from its path in the same change.** If the routed firewall still sits between the workload and the NAT/Proxy firewall, both firewalls inspect the flow.
* **Pilot new rules in a non-enforcing action.** See [Roll out new blocking rules in a non-enforcing action first](#roll-out-new-blocking-rules-in-a-non-enforcing-action-first).
* **For the automated internet firewall, set intentionally isolated subnets to exclude before you create the deployment.** With flexible connectivity, the default, a subnet that routes to the internet gateway [gains outbound access](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall-existing-architectures.html) through the firewall's NAT even when its resources have no public IP address.
* **Expect egress addresses to change when you remove a NAT gateway.** On day one the automated internet firewall filters traffic from existing NAT gateways without translating it again. When you later remove a NAT gateway from the path, that traffic leaves from addresses that the firewall assigns, or from your IPAM pool, so update partner allowlists first.
* **Retire the old inspection path after you confirm coverage.** The automated internet firewall can replace transit gateway-attached firewalls that inspect internet traffic. Remove them once your policy covers the same rules, so internet flows don't keep two owners.

### Data exfiltration prevention

#### Block DNS tunneling with DNS Firewall

DNS tunneling encodes data in DNS queries to exfiltrate information through what appears to be normal DNS traffic. DNS Firewall's managed threat lists include known tunneling domains, and the service can detect anomalous query patterns. Enable the `AWSManagedDomainsMalwareDomainList` and `AWSManagedDomainsAggregateThreatList` in every VPC as a baseline.

#### Restrict S3 access to authorized buckets only

A common exfiltration vector is uploading data to an attacker-controlled S3 bucket using legitimate AWS credentials. A [VPC endpoint policy](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) on the S3 gateway endpoint restricts which buckets are reachable from your VPC and which principals can use the endpoint. This is a control that DNS Firewall and Network Firewall cannot provide because the traffic uses a legitimate AWS endpoint.

```json
{
  "Statement": [
    {
      "Sid": "AllowOrgIdentitiesToOrgBuckets",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "o-your-org-id",
          "aws:ResourceOrgID": "o-your-org-id"
        }
      }
    },
    {
      "Sid": "AllowReadOfRequiredAwsOwnedBuckets",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-aws-owned-bucket/*"
    }
  ]
}
```

The first statement allows a request only when the calling principal and the bucket both belong to your organization, and everything that no statement allows is denied. The second statement is the explicit allowance for AWS-owned buckets that your workloads read, such as package repositories and agent downloads. Name each bucket instead of widening the first statement.

The example is minimal. The reference [S3 endpoint policy](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/vpc_endpoint_policies) also allows AWS service principals (`aws:PrincipalIsAWSService`), which some services that operate in your network need, and names more AWS-owned buckets, so start from it for the full version.

Two incorrect designs are common. A policy that constrains only `aws:ResourceOrgID` lets credentials from any account use your endpoint, so an attacker who holds stolen credentials from outside your organization can move data out through your network. A policy that denies every resource outside the organization breaks workloads that depend on AWS-owned buckets, and the failure appears in production as access denied errors from package managers and agents. Requests without credentials, such as anonymous reads of public data, carry no principal organization and fail the first statement, so allow those by bucket as in the second statement.

#### Build a data perimeter from three objectives, not one policy

A data perimeter is a set of preventive guardrails that allow access only when the identity is trusted, the resource is trusted, and the network is expected. An endpoint policy enforces two of those three at your network edge. The table shows what each policy type enforces. The third objective has to be enforced on the resource, so a design that uses only endpoint policies, or only bucket policies, leaves one side open.

| Boundary | Condition key | On your network (VPC endpoint policies) | On your resources (RCPs and resource policies) | On your identities (SCPs) |
| --- | --- | --- | --- | --- |
| **Trusted identities** | `aws:PrincipalOrgID` | Only your identities use your endpoints | Only your identities access your resources | Not applicable |
| **Trusted resources** | `aws:ResourceOrgID` | Only your resources are reachable through your endpoints | Not applicable | Your identities access only your resources |
| **Expected networks** | `aws:SourceVpce`, `aws:SourceVpc`, `aws:SourceIp` | Not applicable | Your resources are reachable only from your networks | Your identities call AWS only from your networks |

Enforce the third objective on the resource, because no policy on your network can stop a request that never uses your network. A bucket policy that denies requests not arriving through your VPC endpoints protects one bucket; an RCP applies the same condition to every supported resource in the organization, and SCPs apply the network condition to your own principals. Prefer the organization-wide policy types where they are available, and use bucket policies for the exceptions that need their own rules.

Plan the exceptions before you enforce, because each one is a failure mode:

* **AWS service principals and forward access sessions.** Services such as AWS CloudTrail deliver to your bucket as a service principal from AWS-owned networks, and services such as AWS CloudFormation call other services with your credentials from AWS networks. A network deny blocks both unless it exempts them: exempt `aws:PrincipalIsAWSService` in RCPs and endpoint policies, and `aws:ViaAWSService` in RCPs and SCPs. SCPs don't apply to service principals, but they do apply to forward access sessions, because those use your principals' credentials.
* **On-premises and internet-based users.** Requests from on premises that reach AWS through a public endpoint arrive from your NAT or proxy addresses, not from a VPC. Allow those ranges with `aws:SourceIp`, and list IPv6 prefixes as well as IPv4 prefixes. The VPC-based keys are independent of the address family.
* **Compute outside your VPC.** AWS Lambda functions and similar services that run in AWS-owned networks fail a VPC-based network condition. Run them in your VPC where the service allows it. For the rest, the [policy examples](https://github.com/aws-samples/data-perimeter-policy-examples) exclude a role from the network deny with a principal tag (`dp:exclude:network`) that the deny checks, which gives those workloads an exception path.
* **Cross-Region requests.** An endpoint carries only requests to its own Region. A call to a bucket in another Region leaves through the NAT gateway or internet gateway and never meets the endpoint policy. Region restrictions in SCPs cover your own principals. For credentials from outside the organization, block the service endpoints of Regions you don't use with egress filtering, as described in [Combine VPC endpoint policies with DNS Firewall for AWS service traffic](#combine-vpc-endpoint-policies-with-dns-firewall-for-aws-service-traffic).

Extend the pattern to interface endpoints for AWS APIs such as AWS Key Management Service (AWS KMS), AWS Secrets Manager, and AWS Security Token Service (AWS STS). Attach an endpoint policy that names your organization as the only principal source and, where the service supports `aws:ResourceOrgID`, as the only resource owner, so that the endpoint serves your keys and secrets and nothing else. Check each service's support in the [endpoint policy documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-privatelink-support.html), because a service without endpoint policy support allows full access through the endpoint. Endpoints for services that you or a third party publish also allow full access, as described in [Use endpoint policies for defense in depth](../connectivity/within-aws.md#use-endpoint-policies-for-defense-in-depth).

Roll out deny policies in stages. First audit with AWS CloudTrail, which records the endpoint that each API call used, and with VPC Flow Logs, which show API traffic that bypasses your endpoints through the NAT gateway. Then enforce in a test account that runs your real workloads, and only then move the policy to production organizational units. Validate the policies with IAM Access Analyzer before you attach them. An untested deny at the organization root is an outage for every account.

The perimeter complements DNS Firewall and Network Firewall and doesn't replace them. It decides who may call which AWS resource from which network, but it has no view of traffic to non-AWS destinations or of API calls that skip your endpoints. DNS Firewall and Network Firewall control where traffic can go. For AWS service traffic, policy-based control costs less than content inspection: gateway endpoints have no charge, interface endpoints process data at a lower per-GB rate than Network Firewall (see [PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)), and SCPs and RCPs add no charge.

***Key insight:*** *A data perimeter has three sides: trusted identities, trusted resources, and expected networks. Endpoint policies cover two of them at your network edge, and resource-side policies are the only way to cover the third.*

#### Combine VPC endpoint policies with DNS Firewall for AWS service traffic

VPC endpoint policies control *what* you can do through the endpoint (which buckets, which KMS keys). DNS Firewall controls *whether* the workload can resolve non-endpoint paths to AWS services. Together, they ensure that AWS service traffic stays on the private path and is scoped to authorized resources only.

***Key insight:*** *Data exfiltration prevention requires controls at multiple layers — DNS resolution, network path, and API authorization. No single service covers all vectors.*

### Multi-account governance

#### Use AWS Firewall Manager for cross-account DNS Firewall rules

In a multi-account environment, DNS Firewall rules must be consistent across every VPC in every account. Deploying rules manually per account does not scale and creates drift. [AWS Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html) applies DNS Firewall rule group associations automatically to every VPC in scope — including VPCs in accounts created after the policy was defined.

Firewall Manager DNS Firewall policies support priority ordering, so you can layer a central baseline (managed threat lists, organization-wide blocks) with account-level or VPC-level additions without conflict.

#### Centralize Network Firewall policy through Firewall Manager

For environments using AWS Network Firewall (whether in a centralized egress VPC or distributed per-VPC), Firewall Manager manages the firewall policy centrally. Rule groups are defined once and applied across all firewall endpoints in scope. This ensures that a new VPC or account automatically inherits the organization's egress inspection baseline.

#### Manage the automated internet firewall through Network Security Manager

The automated internet firewall takes its policy from [Network Security Manager](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall-how-it-works.html#internet-gateway-firewall-concepts), not from a Firewall Manager policy. An NSM policy combines NSM rules and optional NSM templates, and a deployment binds the policy to a scope: your organization, organizational units, accounts, or specific VPCs. Traffic inspection rules in an NSM policy reference Network Firewall rule groups, either AWS managed or your own, so write the organization baseline as rule groups that both your Firewall Manager policies and your NSM policies can use. Logs from all in-scope VPCs are available [in one place](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall-logging-monitoring.html).

#### Separate rule ownership between central and application teams

A practical model for multi-account egress governance:

| Rule layer | Owner | Scope | Example |
| --- | --- | --- | --- |
| **Baseline block list** | Central security team | All VPCs, all accounts | Managed threat domain lists, known-bad CIDRs |
| **Organization allow list** | Central security team | All VPCs, all accounts | Shared SaaS vendors, OS update repos, common APIs |
| **Workload-specific rules** | Application team | Single VPC or account | Application-specific third-party APIs, partner endpoints |

Firewall Manager's priority ordering makes this layering work: central baseline rules evaluate first, application-team rules layer on top without overriding the baseline, and, in allow-list mode, a central block-all rule evaluates last.

The block-all rule in allow-list mode must have a higher priority number than every allow rule, including the allow rules that application teams add, or it blocks them. In a [Firewall Manager DNS Firewall policy](https://docs.aws.amazon.com/waf/latest/developerguide/dns-firewall-policies.html), put threat blocks in a first rule group and the block-all rule in a last rule group: first rule groups run before the rule groups that account owners associate, and last rule groups run after them, so application-team allow rules always run in between. A last rule group cannot be moved ahead of other groups, so it cannot hold threat rules that must run before the allow list. When rule groups arrive through different Profiles, priority within one Profile does not order a group against a group in another Profile. See [Build the allow list with an Automated Allowlist rule](#build-the-allow-list-with-an-automated-allowlist-rule) for the ordering.

### Rule rollout and audit evidence

#### Roll out new blocking rules in a non-enforcing action first

Deploy every new blocking rule in its non-enforcing action, and change it to enforce only after the logs show it is safe. Egress deny rules that go straight to drop break dependencies that nobody documented, such as package repositories, SaaS APIs, and certificate revocation endpoints, and the outage appears in production because the rule worked as written. AWS WAF already follows this discipline in [Start with AWS Managed Rule Groups, then layer custom rules](perimeter-inbound.md#start-with-aws-managed-rule-groups-then-layer-custom-rules). The same applies to Network Firewall and DNS Firewall.

| Control | Non-enforcing action | What to review during the window | Then enforce by |
| --- | --- | --- | --- |
| **AWS WAF** | Count | AWS WAF logs | Changing the rule action to block |
| **Network Firewall deny rules that you write** | The alert action on the rule | Alert logs and flow logs | Changing the rule action from alert to drop |
| **Network Firewall default-deny allow list** | The alert form of the stateful default action (`aws:alert_established`, or `aws:alert_strict`; strict rule order only), or an `ALERTLIST` domain list rule group | Alert logs and flow logs, for the destinations that the default action would block | Adding the legitimate destinations to the allow list, then changing the default action to its drop form (`aws:drop_established` or `aws:drop_strict`) |
| **Network Firewall managed rule groups** | The [drop-to-alert override](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_StatefulRuleGroupOverride.html) | Alert logs | Removing the override |
| **Network Firewall Next Generation policy** | [Monitor mode](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-v2-policy-mode.html) for the whole policy | Alert logs and the `FirewallDefaultActionApplied` metric | Switching the policy to enforce mode |
| **Automated internet firewall (preview)** | Monitor mode, set in the NSM policy | Access logs and alert logs | Switching the policy to enforce mode |
| **DNS Firewall** | The Alert action, which allows the query and logs it | [Resolver query logs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-query-logs.html) | Changing the action to Block |

These conditions decide whether the window produces usable evidence:

* **Enable the logs before the window starts.** DNS Firewall alerts appear only in Resolver query logs, and Network Firewall alerts appear only when alert logging is configured. A window without logs shows nothing, and silence reads as safety.
* **Size the window to your traffic cycles.** Cover month-end jobs, patch windows, and other periodic dependencies. One to two weeks is a reasonable default, and a weekly or monthly job can need longer.
* **Observe production traffic, not only staging.** Staging rarely reproduces production egress patterns, so it misses real destinations.
* **Know what monitor mode still enforces.** Monitor mode on a Next Generation policy doesn't drop traffic for your rules, but certificate revocation checks with a Drop or Reject action, resolved IP validation with its configured action, TLS connections in the scope of a TLS inspection configuration with a missing or mismatched server name, and some PostgreSQL connections still block. Monitor mode also approximates enforce mode without reproducing it: a flow that a firewall rule would block skips later rules and the IPS engine, and IPS pass actions are logged as alerts, so monitor logs don't match enforce logs flow for flow. It is a whole-policy switch, so use the alert action to trial one new rule on a live policy, and use monitor mode for a new or migrated policy. See [Roll out resolved IP validation in alert mode](#roll-out-resolved-ip-validation-in-alert-mode).
* **Keep the rollback to one change.** Define the action as a single value in infrastructure as code, so reverting a rule that breaks a dependency is a one-line change that goes through the normal pipeline.

Rules that respond to an active incident or a confirmed threat are the exception: enforce them immediately and review the logs afterward.

#### Keep the observation logs as audit evidence

The alert and flow logs from the window show which traffic the rule would have blocked, and the approval to enforce is the decision those logs justify. Store them in Amazon S3 for the retention period that your compliance requirements set, alongside the change record that approved enforcement. Teams that discard these logs cannot show an auditor what a blocking rule had been tested against. Logs carry their own storage and processing cost, so enable only the log types that the review needs (alert, flow, or TLS) and expire them with a lifecycle policy once the retention period ends. If the window ran in monitor mode, the logs are an approximation of enforce-mode behavior, and an auditor will ask about that.

***Key insight:*** *Every new blocking rule starts in a non-enforcing action. The logs from that window are both the test result and the evidence that justified enforcement.*

### IPv6 egress security

#### Apply security group outbound rules for IPv6 traffic

The [egress-only internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html) allows outbound IPv6 traffic and blocks unsolicited inbound — it is the IPv6 equivalent of a NAT gateway's one-way behavior. But it does not filter outbound traffic. Security groups remain the first control: restrict outbound IPv6 rules to the ports and protocols the workload actually needs, just as you do for IPv4.

A common mistake is leaving the default `0.0.0.0/0` and `::/0` outbound rules in place. Remove the default allow-all outbound rule and replace it with explicit rules for the workload's actual egress requirements.

#### Use DNS Firewall identically for IPv4 and IPv6

DNS Firewall operates at the resolution layer and is protocol-agnostic — it blocks domain resolution regardless of whether the resulting connection would use IPv4 or IPv6. Your DNS Firewall rules apply equally to both address families with no additional configuration.

#### Understand that there is no managed NAT66

AWS does not offer a managed NAT for IPv6. IPv6 egress is always decentralized (per-VPC egress-only internet gateway) and cannot be centralized through a shared egress VPC the way IPv4 can. This means:

* IPv6 egress inspection must happen per-VPC (Network Firewall endpoints in each VPC, or the automated internet firewall at each internet gateway) or at the DNS layer (DNS Firewall, which is centrally managed regardless of egress topology).
* There is no IPv6 equivalent of routing all egress through a centralized NAT gateway for inspection.
* For organizations that require a single physical inspection point, this is a factor in IPv6 adoption planning.

***Key insight:*** *IPv6 egress security relies on security groups and DNS Firewall as the primary controls. The egress-only IGW provides directionality (outbound-only) but not filtering — your security posture must not depend on it alone.*

### Cost optimization

#### Deploy DNS Firewall before Network Firewall

DNS Firewall costs fractions of a cent per million queries. Network Firewall charges hourly per endpoint plus per-GB processing. By blocking unauthorized domains at the DNS layer first, you prevent those connections from generating traffic that Network Firewall would then need to inspect. In high-egress environments, this ordering can reduce Network Firewall processing costs significantly.

| Service | Pricing model | Typical cost driver |
| --- | --- | --- |
| **Security groups** | Free | None |
| **Route 53 DNS Firewall** | Per million queries processed | Query volume (typically negligible) |
| **AWS Network Firewall** | Per endpoint-hour + per GB processed | Traffic volume through firewall endpoints |
| **NAT gateway** | Per hour + per GB processed | All IPv4 egress traffic volume |
| **VPC Endpoints (interface)** | Per hour + per GB processed | AWS API call volume |
| **VPC Endpoints (gateway)** | Free | None |

#### Use VPC endpoints to reduce NAT gateway processing charges

Every API call to S3, DynamoDB, or other AWS services that traverses a NAT gateway incurs processing charges. Gateway endpoints for S3 and DynamoDB are free and remove that traffic from the NAT path entirely. Interface endpoints for high-traffic services (ECR, CloudWatch Logs, STS, KMS) often pay for themselves in avoided NAT charges within days.

#### Right-size Network Firewall deployment

Network Firewall charges per endpoint-hour. In a decentralized model, every VPC with a firewall endpoint pays that hourly cost. Not every VPC needs full traffic inspection — workloads with no internet egress, or workloads whose egress is fully covered by DNS Firewall and security groups, don't need a Network Firewall endpoint. Reserve Network Firewall for VPCs that handle sensitive data or have complex egress requirements that DNS Firewall alone cannot cover.

## When to use each outbound control

Each control addresses a different part of the egress problem. The question is not which one to use — it's which combination fits your workload's risk profile and budget.

**Security groups (outbound rules)** are the right choice when:

* You need port and protocol restrictions on egress (always — this is baseline)
* The workload's destinations are identifiable by IP range or prefix list
* You want zero-cost, zero-latency egress control

Security groups are **not sufficient alone** when:

* Destinations are identified by domain name rather than IP (use DNS Firewall)
* You need visibility into what traffic is actually flowing outbound (use Network Firewall or VPC Flow Logs)

**Route 53 DNS Firewall** is the right choice when:

* You want the cheapest effective egress control beyond security groups
* Workloads reach external services by domain name (the vast majority of cases)
* You need organization-wide domain blocking or allow-listing
* You want to prevent DNS tunneling

DNS Firewall is **not sufficient alone** when:

* Workloads connect to hardcoded IPs (use Network Firewall)
* You need payload inspection or IPS signatures (use Network Firewall)
* You need to filter by URL path, not just domain (use Network Firewall with TLS inspection; see [Decrypt only the flows that need content inspection](#decrypt-only-the-flows-that-need-content-inspection)). A NAT/Proxy firewall in explicit proxy mode can scope decryption to the domains that need it. TLS inspection doesn't work through VPC endpoint associations in other accounts

**AWS Network Firewall** is the right choice when:

* You need stateful inspection of outbound traffic (IPS, protocol enforcement)
* Compliance requires logging of all outbound connections with deep metadata
* You must catch connections to hardcoded IPs that bypass DNS
* Domain filtering via SNI, or via resolved IP validation for non-TLS protocols, is needed as a backstop to DNS Firewall
* Egress policy must differ between Amazon ECS or Amazon EKS workloads that share a VPC or subnet (use container associations)

Network Firewall is **not the right choice** when:

* DNS Firewall alone covers your domain-filtering needs (avoid the cost)
* The workload has no internet egress (no traffic to inspect)
* Budget constraints make per-endpoint-hour charges prohibitive (use DNS Firewall as primary)

A **NAT/Proxy firewall** is the right choice when:

* You're replacing a self-hosted Squid or other forward-proxy fleet. The proxy hostname resolves only to the firewall endpoint in the client's own Availability Zone, with no failover, so run the firewall in every Availability Zone that has clients
* Centralized IPv4 egress must serve VPCs with overlapping CIDRs through one set of egress IP addresses. Its NAT gateways use IPv4 addresses, so IPv6 still exits each VPC through its egress-only internet gateway (see [Understand that there is no managed NAT66](#understand-that-there-is-no-managed-nat66)). For the full NAT comparison, see [Choose a NAT option by traffic pattern](../connectivity/internet.md#choose-a-nat-option-by-traffic-pattern).
* You want to decrypt only selected domains (see [Decrypt only the flows that need content inspection](#decrypt-only-the-flows-that-need-content-inspection))
* You want one managed component that filters and translates, with one set of egress addresses for proxied and non-proxied traffic (see [Keep proxied and non-proxied egress on one NAT/Proxy firewall](#keep-proxied-and-non-proxied-egress-on-one-natproxy-firewall))

A NAT/Proxy firewall is **not the right choice** when:

* The destination or your rules must see the client source IP (use a routed firewall)
* The firewall must attach to a transit gateway or AWS Cloud WAN (use a routed firewall)

The **automated internet firewall** (preview) is the right choice when:

* Central security must guarantee inspection of internet traffic in VPCs that other teams own, without owning their routes
* New VPCs must be covered as soon as they're created

The automated internet firewall is **not the right choice** when:

* Workloads depend on a preview limitation, such as NAT64, Regional NAT, or subnets in Local Zones (see the [preview notes](https://docs.aws.amazon.com/network-firewall/latest/developerguide/internet-gateway-firewall.html))
* A NAT/Proxy firewall or a routed firewall already owns the same internet flows and you don't plan to retire it

**Egress TLS inspection** is the right choice when:

* A regulatory or security requirement means the firewall must see inside the encrypted traffic
* The flows that need inspection come from identifiable workloads, so the scope can name their source ranges and destination ports
* You can distribute the signing CA to every client in scope before you enable it

Egress TLS inspection is **not the right choice** when:

* Domain allow-listing on the SNI with default-deny, DNS Firewall, and resolved IP validation already meet the requirement (the default)
* Clients pin certificates, use mutual TLS, or use Encrypted Client Hello. Keep them out of scope unless testing shows they work, because the firewall presents its own certificate to the client and doesn't pass a client certificate on to the destination
* You would apply it to all outbound traffic with a catch-all scope instead of the specific flows that need it

**VPC Endpoints** are the right choice when:

* Workloads call AWS services (always — deploy endpoints for services in use)
* You want to reduce NAT gateway processing costs
* Security policy requires AWS API traffic to stay off the internet path

## Combining outbound controls with other services

| Combination | Outbound control provides | Other service provides |
| --- | --- | --- |
| **DNS Firewall + VPC Endpoints** | Domain-based blocking for internet-bound traffic | Path elimination for AWS service traffic (never hits DNS Firewall for endpoint-resolved names) |
| **DNS Firewall + Network Firewall** | First-pass domain filtering at DNS resolution (cheap, fast) | Second-pass inspection of actual traffic (catches hardcoded IPs, IPS signatures, protocol violations) |
| **Network Firewall + NAT gateway** | Stateful inspection before traffic exits | Address translation and egress path for IPv4: with a routed firewall, your own NAT gateway after the firewall endpoint, which preserves the client source IP through inspection; with a NAT/Proxy firewall, NAT gateways that the firewall creates, which replace the client source IP; with the automated internet firewall (preview), native NAT at the internet gateway, with no NAT gateway |
| **Security Groups + DNS Firewall** | Port/protocol restriction at the ENI | Domain-based restriction at DNS resolution |
| **Firewall Manager + DNS Firewall** | Centralized policy definition and automatic deployment | Per-VPC DNS query filtering |
| **Firewall Manager + Network Firewall** | Centralized rule group management across accounts | Per-VPC or centralized-VPC traffic inspection |
| **VPC Endpoints + Endpoint Policies** | Private path for AWS service traffic | Authorization scoping (restrict to org buckets, specific KMS keys) |
| **Endpoint Policies + SCPs and RCPs** | Identity and resource scoping at your network edge | Organization-wide resource-side enforcement of expected networks (data perimeter) |
| **DNS Firewall + CloudWatch** | Domain filtering and blocking | Alerting on blocked queries, dashboards for egress patterns |
| **Network Firewall + Amazon ECS / Amazon EKS** | Per-workload egress rules using container associations | Task and pod lifecycle events that keep the source IP set current |

## Centralized vs. decentralized egress inspection

The [Internet Connectivity](../connectivity/internet.md) page covers the architectural trade-offs of centralized vs. decentralized egress from a connectivity perspective. From a security lens, the key question is: **where does inspection happen?**

| Dimension | Decentralized inspection | Centralized inspection | Automated internet firewall (preview) |
| --- | --- | --- | --- |
| **Inspection placement** | Network Firewall endpoints per-VPC, DNS Firewall per-VPC (managed centrally) | Single Network Firewall in shared egress VPC, reached through Transit Gateway or Cloud WAN, or through endpoint associations of a NAT/Proxy firewall | Inline at the internet gateway of every VPC in scope |
| **Policy consistency** | Achieved through Firewall Manager — same rule groups everywhere | Achieved by single inspection point — all traffic passes through one firewall | Achieved through a Network Security Manager deployment, which extends to new VPCs in scope |
| **IPv6 support** | Works naturally (IPv6 egress is per-VPC by design) | IPv6 cannot be centralized (no managed NAT66), so IPv6 inspection is per-VPC regardless | Inspected at each internet gateway without translation; no NAT64 in preview |
| **Failure domain** | Firewall issue affects one VPC | Firewall issue affects all consuming VPCs | Per-VPC firewall; a policy issue affects every VPC in the deployment's scope |
| **Cost at scale** | Per-VPC endpoint hours accumulate | One set of endpoints, but Transit Gateway/Cloud WAN processing on every flow; endpoint associations avoid transit processing but add endpoints in each VPC | No NAT gateways for outbound-only and flexible subnets; see [Network Firewall pricing](https://aws.amazon.com/network-firewall/pricing/) for its dimensions |
| **Visibility** | Per-VPC flow logs and firewall logs | Single pane of glass for all egress traffic | Central view of internet activity from all VPCs in scope |
| **Best fit** | Smaller environments, team autonomy, dual-stack workloads | Large environments with dedicated security operations, IPv4-heavy traffic, compliance mandating single inspection point | Many VPCs owned by different teams, where central security must guarantee inspection without owning routes |

***Key insight:*** *Centralized and decentralized inspection both deliver uniform policy when managed through Firewall Manager. The difference is whether the data plane is distributed (per-VPC endpoints) or concentrated (shared egress VPC). Choose based on operational model and cost, not on policy consistency — both achieve it.*

## Documentation

<div class="grid cards" markdown>

*   :material-file-document: **Route 53 DNS Firewall**

    ---

    Domain-based filtering for DNS queries from your VPCs, including managed domain lists and custom rules.

    [:octicons-arrow-right-24: DNS Firewall documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html)

*   :material-file-document: **AWS Network Firewall**

    ---

    Managed stateful firewall with Suricata-compatible IPS, domain filtering, and protocol inspection.

    [:octicons-arrow-right-24: Network Firewall documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html)

*   :material-file-document: **Network Firewall container associations**

    ---

    Dynamic IP sets for Amazon ECS tasks and Amazon EKS pods, attribute filters, rule group references, and sharing.

    [:octicons-arrow-right-24: Container associations documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/container-associations.html)

*   :material-file-document: **Network Firewall TLS inspection**

    ---

    TLS inspection configurations, certificate requirements, scope, and the considerations and limitations that apply to decrypted traffic.

    [:octicons-arrow-right-24: TLS inspection documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-configurations.html)

*   :material-file-document: **Certificates for TLS inspection**

    ---

    CA certificate requirements for outbound inspection, certificate revocation checking, and how to use a subordinate CA from AWS Private CA.

    [:octicons-arrow-right-24: TLS inspection certificate documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-certificate-requirements.html)

*   :material-file-document: **AWS Firewall Manager**

    ---

    Centralized security policy management across AWS Organizations for AWS WAF, Network Firewall, DNS Firewall, and security groups.

    [:octicons-arrow-right-24: Firewall Manager documentation](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html)

*   :material-file-document: **VPC Endpoints (AWS PrivateLink)**

    ---

    Private connectivity to AWS services without internet gateway, NAT, or public IP requirements.

    [:octicons-arrow-right-24: PrivateLink documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

*   :material-file-document: **Building a Data Perimeter on AWS**

    ---

    Whitepaper that defines the identity, resource, and network objectives, the policy types that enforce each, and the exceptions to plan for.

    [:octicons-arrow-right-24: Data perimeter whitepaper](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html)

*   :material-github: **Data perimeter policy examples**

    ---

    Sample SCPs, RCPs, and VPC endpoint policies for each perimeter objective, including the service principal and AWS-owned resource exceptions.

    [:octicons-arrow-right-24: Policy examples repository](https://github.com/aws-samples/data-perimeter-policy-examples)

*   :material-file-document: **VPC endpoint policies**

    ---

    How endpoint policies work, which endpoints support them, and the default full-access policy.

    [:octicons-arrow-right-24: Endpoint policy documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html)

*   :material-currency-usd: **NAT gateway pricing**

    ---

    Per-hour and per-GB processing charges that drive the cost case for VPC endpoints and DNS Firewall as first-line controls.

    [:octicons-arrow-right-24: NAT gateway pricing](https://aws.amazon.com/vpc/pricing/)

*   :material-file-document: **Network Firewall NAT/Proxy firewall**

    ---

    Explicit forward proxy and NAT gateways that the firewall creates, requirements, settings fixed at creation, and differences from a routed firewall.

    [:octicons-arrow-right-24: NAT/Proxy firewall documentation](https://docs.aws.amazon.com/network-firewall/latest/developerguide/nfw-proxy.html)

</div>

## Related pages

**Relationship to other Security topics:**

* **[Perimeter Controls](perimeter-inbound.md)**: Covers inbound traffic filtering — the other half of network security. Outbound controls complement perimeter controls to form a complete security posture.
* **[Network Segmentation](segmentation.md)**: Controls east-west traffic between workloads. Outbound controls handle north-south traffic leaving your environment.

**Relationship to Connectivity:**

* **[Internet Connectivity](../connectivity/internet.md)**: Covers the architectural decision of centralized vs. decentralized egress, NAT gateway modes, and IPv6 egress paths. This page layers security controls on top of those connectivity patterns.
* **[Within AWS Connectivity](../connectivity/within-aws.md)**: Transit Gateway and Cloud WAN are the transit layer that enables centralized egress inspection when that pattern is chosen.

**Relationship to Foundation:**

* **[Amazon VPC](../foundation/vpc.md)**: VPCs are the boundary within which outbound controls operate. Security groups, route tables, and VPC endpoints are all VPC-level constructs.
* **[Subnets](../foundation/subnets.md)**: Subnet design determines where NAT gateways, Network Firewall endpoints, and egress-only IGWs are placed.
