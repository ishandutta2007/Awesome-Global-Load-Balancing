# Awesome-Global-Load-Balancing
<<<<<<< HEAD

=======
>>>>>>> 6caa60ba604e39828beefbc62e65e2b87485c98e
## Top Global Load Balancing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Global Server Load Balancing, Application Delivery & Self-Hosted ADC Platforms*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Load Balancing**. These tools distribute traffic across geographically distributed data centers, clouds, and edge locations—using DNS-based global server load balancing (GSLB), health checks, and policy-driven routing to send users to the best-performing available site.



**Examples** include Cloudflare Load Balancing, AWS Elastic Load Balancing, F5 BIG-IP GTM, HAProxy Enterprise, NGINX Plus, Avi (VMware NSX Advanced Load Balancer), Kemp LoadMaster, Citrix ADC, Fastly, Akamai GTM, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the proxy and DNS layers**, though **global anycast networks and managed GSLB remain commercial**. **HAProxy** provides open-source local load balancing with VRRP high availability and GSLB capabilities in the enterprise edition. **NGINX** offers open-source reverse proxy and load balancing with health checks. **CoreDNS** and **PowerDNS** provide open-source DNS infrastructure that can be scripted for GSLB-style routing. The gap versus SaaS is **global edge presence and managed health-check distribution**—Cloudflare's Load Balancing runs on its anycast network, and Akamai GTM leverages the Akamai Cloud platform for real-time internet conditions.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



- **[Cloudflare Load Balancing](https://www.cloudflare.com/load-balancing/)**  

  **DNS-based global load balancing on Cloudflare's anycast network**—pricing is base fee plus usage. **Base fee (Free/Pro/Business)**: **$5/month for up to 2 origin servers**; additional origins up to 20 at **$5/month each**. **Usage**: **first 500,000 DNS queries free**, then **$0.50 per additional 500,000 queries**. **Geo-routing**: **$10/month** for global traffic routing based on geolocation. **Health checks**: every **60 seconds included**; **30 seconds adds $10/month**; **15 seconds adds $15/month**. **Health check locations**: **1 location included**; up to 3 adds **$10/month**; up to 5 adds **$15/month**. **Enterprise**: custom pricing with health checks from every Cloudflare data center . **Best for**: Cloudflare customers wanting DNS-based global load balancing with granular health-check configuration—accepting per-origin and per-query pricing.



- **[AWS Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/)**  

  **Four load balancer types with pay-as-you-go pricing**—Application Load Balancer (ALB), Network Load Balancer (NLB), Gateway Load Balancer (GWLB), and Classic Load Balancer. **ALB/NLB/GWLB**: charged per hour (partial hours billed as full) plus **Load Balancer Capacity Units (LCUs)** consumed per hour. **LCU dimensions**: new connections per second (**25 LCUs per second**), active connections per minute (**3,000 LCUs per minute**), processed bytes per hour (**1 GB per LCU** for EC2/container/IP targets; **0.4 GB per LCU** for Lambda), and rule evaluations (first 10 free; **2.00 LCU** for rule evaluations beyond 10) . **Classic Load Balancer**: hourly charge plus **GB data processed**. **Free tier**: new AWS customers get **750 hours/month** (Classic + ALB combined), **15 GB** Classic data processing, and **15 ALB LCUs** . **Data transfer charges** apply separately. **Best for**: AWS-native teams wanting managed load balancing with granular LCU-based pricing—accepting that costs scale with connection volume, bandwidth, and rule complexity.



- **[F5 BIG-IP Global Traffic Manager (GTM)](https://www.f5.com/products/big-ip/global-traffic-manager)**  

  **DNS-based GSLB that distributes traffic across global data centers**—uses load balancing algorithms, topology-based routing, and iRules to control traffic according to business policies, data center conditions, network conditions, and application performance . **Dynamic ratio load balancing**: solves the "winner takes all" problem by distributing traffic proportionally to site performance and capacity. **Topology-based routing**: uses IP geolocation (Quova database) to send clients to the nearest data center. **Hops mode**: uses traceroute to send clients to the data center with the fewest router hops from their LDNS . **Infrastructure monitoring**: collects performance and availability metrics from data centers, ISP connections, servers, and caches—with pre-defined health monitors for **18+ application types** including SAP, Oracle, LDAP, and MySQL . **AutoDiscovery**: retrieves configuration from distributed BIG-IP systems without duplicate configuration. **Best for**: enterprises with distributed data centers needing sophisticated, policy-driven GSLB—accepting F5's enterprise licensing and operational complexity.



- **[HAProxy Enterprise](https://www.haproxy.com/enterprise)**  

  **Enterprise edition of HAProxy with GSLB and advanced traffic management**—runs on Azure at **$0.35/hour plus Azure infrastructure costs** . **Capabilities**: high-performance load balancing for HTTP, TCP, UDP, QUIC, MQTT, gRPC, FastCGI, and FIX; SSL/TLS termination with **2 million RPS on a single Azure Arm-based instance**; **VRRP high availability**; **global server load balancing (GSLB)**; route health injection (RHI); zero-downtime dynamic updates . **Security modules** (WAF, bot management) available on request—not included in public cloud images from version 3.4 onward. **HAProxy Fusion Control Plane** provides full-lifecycle management, observability, and automation across multi-cluster, multi-cloud deployments. **Best for**: organizations wanting enterprise-grade HAProxy with GSLB and support—accepting that GSLB and security modules require the enterprise edition.



- **[NGINX Plus](https://www.nginx.com/products/nginx/)**  

  **Commercial application delivery platform with load balancing, caching, and monitoring**—runs on Azure with **Standard V3 plan** pricing: **$0.25/hour fixed deployment** plus **$0.01 per NCU per hour** (230 NCUs in example = $2.30/hour) plus **$0.01 per GB data processing** . **Regional tiers**: Tier 1 (East US 2, North Europe) at **$0.008/NCU-hour**; Tier 2 at **$0.01064/NCU-hour**; Tier 3 at **$0.01328/NCU-hour**. **WAF** adds cost: Tier 1 **$0.0144/NCU-hour** with fixed deployment **$0.45/hour** (vs. $0.25 without WAF) . **Best for**: organizations already invested in NGINX wanting commercial support, active health checks, and advanced monitoring—accepting NCU-based pricing that scales with traffic.



- **[Avi Load Balancer (VMware NSX Advanced Load Balancer)](https://avinetworks.com/)**  

  **Software-defined load balancing with multi-cloud, WAF, and analytics**—built on software-defined principles separating data plane (Service Engines) from control plane (Controllers) . **Deployment**: centrally managed pool of load balancing resources on commodity x86 servers, VMs, or containers—scales without managing disparate appliances. **Editions**: **Enterprise with Cloud Services** (all features + SaaS-delivered cloud services), **Enterprise** (load balancer, GSLB, WAF, container ingress), and **Basic** (restricted features, replacement for NSX LB) . **GSLB**: included in Enterprise edition. **WAF**: included in Enterprise edition. **Analytics**: Health score rates application health out of 100 . **Critical caveats from Gartner reviews**: "bug heavy"—each OS upgrade introduces bugs; analytics can overwhelm the system; price "gone through the roof" with VMware acquisition; integration with other VMware products is complex . **Best for**: VMware-centric organizations wanting software-defined load balancing integrated with NSX-T—accepting documented bug and pricing concerns.



- **[Kemp LoadMaster](https://kemptechnologies.com/)**  

  **Application delivery controller with load balancing, WAF, and GSLB**—available as virtual, hardware, or cloud appliance . **GSLB**: enabled via **Enterprise Plus licenses**—provides multi-data-center and multi-cloud resilience by routing traffic across geographically distributed locations . **Security**: WAF built on **ModSecurity** core rule set (same as Amazon and Google WAFs)—protects against OWASP Top 10; supports LDAP, RADIUS, SAML, OIDC, and multi-factor authentication; **zero-trust access gateway** built from layered features (GSLB IP reputation blocking, WAF, content rules, rate limiting) . **High availability**: active-passive pair with bidirectional configuration sync. **LoadMaster 360**: single dashboard across on-prem, cloud, and hybrid estates . **Best for**: organizations wanting a mature ADC with GSLB and WAF in one platform—accepting that GSLB requires Enterprise Plus licensing.



- **[Citrix ADC (NetScaler)](https://www.citrix.com/products/citrix-adc/)**  

  **Application delivery controller with load balancing, GSLB, and security**—virtual servers (VIPs) abstract servers; services represent applications on servers; monitors track service availability . **Load balancing virtual servers**: receive and redirect requests to appropriate servers based on configured algorithms. **Multiple virtual servers** can share the same VIP address but different ports/protocols. **Persistence**: can maintain source IP-based persistence—directing all requests from a specific IP to the same server . **Best for**: enterprises already invested in Citrix ADC wanting load balancing integrated with their existing ADC estate.



- **[Fastly](https://www.fastly.com/)**  

  **Edge cloud platform with load balancing capabilities**—network services packages from **Basic (100M requests/month)** to **Ultimate (5B requests/month)** . **Health checks**: **1 health check every 5 minutes** on Basic/Starter/Advantage; **4 checks per minute** on Ultimate. **Backends**: 50 (Basic), 100 (Starter), 200 (Advantage), 400 (Ultimate). **mTLS**: 2 domains (Basic), unlimited (Starter+). **Fastly TLS**: 20 domains (Basic) to 150 domains (Ultimate) . **Best for**: teams already on Fastly wanting load balancing integrated with edge caching and compute—accepting that Fastly is a CDN-first platform, not a dedicated GSLB product.



- **[Akamai Global Traffic Management (GTM)](https://www.akamai.com/products/global-traffic-management)**  

  **DNS-based GSLB leveraging Akamai's global cloud platform**—policy-based load balancing that responds to real-time internet conditions to minimize latency . **Load balancing types**: mapping by geography, CIDRs, and ASNs; weighted random load balancing; **performance-based load balancing**; and **performance-based load balancing with load feedback** (routes to nearest data center with most available utilization) . **EDNS standard**: precisely and dynamically maps end users to nearest data centers. **Failover**: directs requests to alternate location upon primary site failure—even across providers. **SLA**: **100% uptime SLA guarantee**, even during DDoS events. **CLI**: extensible toolkit for managing GTM configurations from the command line . **Best for**: enterprises wanting GSLB backed by Akamai's global network and real-time internet intelligence—accepting Akamai's enterprise pricing.



## Open-Source GitHub Projects



- **[HAProxy (open source)](https://github.com/haproxy/haproxy)**  

  **The world's fastest and most widely used software load balancer**—high-performance TCP/HTTP load balancing, SSL/TLS termination, content switching, and health checks. **GSLB**: **not included in the open-source edition**—requires HAProxy Enterprise . **High availability**: VRRP keepalived integration for active-passive failover. **Best for**: teams wanting the most performant open-source proxy for local load balancing—accepting that GSLB, WAF, and enterprise support require the commercial edition.



- **[NGINX (open source)](https://github.com/nginx/nginx)**  

  **Open-source reverse proxy and load balancer**—HTTP/TCP/UDP load balancing, caching, SSL termination, and basic health checks. **Active health checks**: **not included in open-source NGINX**—requires NGINX Plus. **Best for**: teams wanting a proven, lightweight reverse proxy for local load balancing—accepting that active health checks and advanced monitoring require the commercial edition.



- **[CoreDNS](https://github.com/coredns/coredns)**  

  **DNS server with plugin-based architecture**—can be extended for GSLB-style routing using plugins like `health`, `loadbalance`, and custom middleware. **Best for**: teams wanting to build custom DNS-based global load balancing on open-source infrastructure—accepting that you must implement health-check logic and geo-routing yourself.



- **[PowerDNS](https://github.com/PowerDNS/pdns)**  

  **Authoritative DNS server with scripting capabilities**—can be combined with GeoIP backends and health-check scripts for custom GSLB. **Best for**: teams wanting a programmable DNS foundation for custom global traffic management—accepting that GSLB logic is built on top, not built in.



- **[Keepalived](https://github.com/acassen/keepalived)**  

  **VRRP implementation for Linux**—provides high availability and failover for load balancers and services. **Best for**: teams building HA load balancer pairs with open-source tools—often paired with HAProxy or NGINX.



### Additional Strong Open-Source Options



- **Envoy** — Open-source edge and service proxy with advanced load balancing, health checking, and traffic management—often used as a data plane for custom global load balancing. **Best for**: teams building service mesh or custom ADC solutions needing programmable traffic control.

- **Traefik** — Open-source reverse proxy and load balancer with automatic service discovery and Let's Encrypt integration. **Best for**: Kubernetes and container environments needing dynamic load balancing without manual configuration.



**Frameworks for building custom systems**: For **local load balancing with high performance**, **HAProxy** provides the fastest open-source proxy—accepting that GSLB requires the enterprise edition. For **lightweight reverse proxy with caching**, **NGINX** provides proven HTTP/TCP/UDP load balancing—accepting that active health checks require NGINX Plus. For **custom DNS-based GSLB**, **CoreDNS** or **PowerDNS** provide programmable DNS foundations—accepting that health-check and geo-routing logic must be built on top. For **high availability**, **Keepalived** provides VRRP failover—often paired with HAProxy or NGINX. **No open-source project matches Cloudflare's anycast network GSLB**, **Akamai GTM's real-time internet intelligence**, or **F5 GTM's 18+ application-specific health monitors**—those are commercial platform capabilities.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Local load balancing vs. global server load balancing (GSLB) are distinct**: HAProxy and NGINX (open source) provide **local** load balancing—distributing traffic across servers in one location. **GSLB** distributes traffic across geographically distributed data centers—and is **not included in open-source HAProxy or NGINX**—it requires HAProxy Enterprise, NGINX Plus, or a commercial GSLB platform like Cloudflare, F5 GTM, or Akamai GTM.

- **Cloudflare Load Balancing pricing is per-origin and per-query**: **$5/month for 2 origins**, **$5/month per additional origin**, **$0.50 per 500K DNS queries** beyond the first 500K free. Geo-routing adds **$10/month**; faster health checks (15s vs. 60s) add **$15/month**; more health-check locations add **$10–$15/month** .

- **AWS ELB LCU pricing scales with four dimensions**: new connections, active connections, processed bytes, and rule evaluations—whichever is highest determines the LCU count for that hour . Rule evaluations beyond 10 cost **2.00 LCU** per hour. Lambda targets process **0.4 GB per LCU** vs. **1 GB per LCU** for EC2/container/IP targets .

- **Avi Load Balancer has documented reliability concerns**: Gartner reviewers report "bug heavy" releases, analytics that can overwhelm the system, price increases after VMware acquisition, and complex integration with other VMware products . Evaluate against your operational tolerance.

- **Kemp LoadMaster GSLB requires Enterprise Plus licenses**: GSLB is not included in the base LoadMaster license—it requires Enterprise Plus . The WAF is built on ModSecurity and protects against OWASP Top 10, but is **not a replacement for a perimeter firewall**—it inspects HTTP/HTTPS traffic only .

- **HAProxy Enterprise GSLB and security modules are not in the open-source edition**: GSLB requires the enterprise edition . Security modules (WAF, bot management) are **not included in public cloud images from version 3.4 onward**—contact HAProxy Technologies to upgrade .

- **NGINX Plus active health checks require the commercial edition**: Open-source NGINX does not include active health checks—they are an NGINX Plus feature . NCU pricing varies by region tier: Tier 1 (East US 2, North Europe) at **$0.008/NCU-hour**; Tier 2 at **$0.01064/NCU-hour**; Tier 3 at **$0.01328/NCU-hour** .

- **Fastly is a CDN-first platform, not a dedicated GSLB product**: Health checks are limited to **1 per 5 minutes** on most tiers—not suitable for rapid failover . Fastly's load balancing capabilities are bundled with network services packages, not sold as standalone GSLB.

- **Akamai GTM's 100% uptime SLA is a vendor guarantee**: The SLA covers availability, but performance claims (minimal latency) are vendor-published and should be validated against your specific traffic patterns and origin locations .



---



**Made for network engineers, platform architects, and infrastructure teams evaluating global load balancing and application delivery infrastructure.**  

Let's make load balancing choices more open, GSLB-aware, and honestly scoped.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Global-Load-Balancing&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Global-Load-Balancing_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Global-Load-Balancing_growth.svg">
  </picture>
</a>
