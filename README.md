<p align="center">
  <img src="assets/banner.svg" alt="Awesome Global Load Balancing Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome-Global-Load-Balancing

## 🚀 Top Global Load Balancing Ecosystem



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



## Sector Overview & Market Dynamics

The global load balancer market (including GSLB and cloud load balancing) is valued at **$8.68B–$9.36B in 2026** (up from $7.0B–$8.06B in 2025, growing at ~13%–16% CAGR), while the traditional Application Delivery Controller (ADC) segment accounts for **$3.7B–$5.65B**. The sector is **concentrated at the top and fragmented beneath**: a few established giants (F5, NetScaler, Akamai, hyperscalers) control over 50% of enterprise spend, while a long tail of specialized, edge, and open-source vendors compete for cloud-native and mid-market workloads.

## SaaS/Hosted Platforms

| Product | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/)** | **$128.73B** FY25 revenue (~$184B Q3 2026 run rate, AWS) | **$0.0225/hr** (ALB) + $0.008/LCU-hr; data transfer separate | **12-month Free Tier**: 750 hrs/month (Classic + ALB combined), 15 GB Classic data processing, and 15 ALB LCUs | AWS-native teams wanting managed load balancing with granular LCU-based pricing |
| **[Avi Load Balancer (VMware NSX ALB)](https://avinetworks.com/)** | **$106.5B** FY26 revenue (Broadcom) | **~$0.30+/hr** (BYOL/CSP) via Service Units (SUs) & VCF bundles | **30-day** built-in Evaluation (20 Service Units) or **90-day** Broadcom Support Portal trial | VMware-centric organizations wanting software-defined LB integrated with NSX-T |
| **[Citrix ADC (NetScaler)](https://www.citrix.com/products/citrix-adc/)** | **$16.5B** Citrix buyout (Cloud Software Group, private) | **~$0.30+/hr** (VPX on AWS Marketplace) or annual enterprise subscription | **30-day** evaluation / PoC license (NetScaler VPX Express) via Citrix/NetScaler portal | Enterprises already invested in Citrix ADC wanting integrated GSLB |
| **[Akamai Global Traffic Management (GTM)](https://www.akamai.com/products/global-traffic-management)** | **$4.45B** FY26E revenue ($4.21B FY25) | **Annual enterprise contract** (per-DC GTM failover & weighted routing modules) | **Scoped PoC trial** (time-bound technical evaluation provisioned via Akamai Sales) | Enterprises wanting GSLB backed by Akamai's global network and 100% uptime SLA |
| **[F5 BIG-IP Global Traffic Manager (GTM)](https://www.f5.com/products/big-ip/global-traffic-manager)** | **$3.42B** FY26 revenue ($3.09B FY25) | **~$0.45+/hr** (BIG-IP VE on AWS Marketplace) or 1–3 yr subscription | **30-day** free trial for BIG-IP VE via MyF5 portal (1 Mbps throughput cap for lab testing) | Enterprises with distributed data centers needing policy-driven GSLB |
| **[NGINX Plus](https://www.nginx.com/products/nginx/)** | **$3.42B** FY26 revenue (F5, Inc.) | **$2,500/year** per instance (or **$0.25/hr** + $0.01/NCU-hr on Azure) | **30-day** free evaluation trial directly from F5 NGINX or via AWS/Azure Marketplaces | Organizations invested in NGINX wanting commercial support and active health checks |
| **[Cloudflare Load Balancing](https://www.cloudflare.com/load-balancing/)** | **$2.7B+** TTM revenue ($2.17B FY25) | **$5/month** add-on (up to 2 origins, 500k free DNS queries; +$10/mo geo-routing) | **Free DNS Plan** (basic round-robin A/AAAA DNS records; no active health checks or intelligent failover) | Cloudflare customers wanting low-cost, anycast DNS-based GSLB |
| **[Kemp LoadMaster](https://kemptechnologies.com/)** | **$800M+** ARR (Progress Software) | **~$1,500–$1,800** entry virtual license (GSLB requires Enterprise Plus) | **Free forever** Virtual LoadMaster (throughput-capped for dev/QA) + **30-day** commercial trial | Organizations wanting a mature ADC with GSLB and ModSecurity WAF in one platform |
| **[Fastly](https://www.fastly.com/)** | **$746M** FY26E revenue ($624M FY25) | **$50/month** minimum usage-based (or **$1,500/mo** Basic package for 100M reqs) | **Free Developer Account** (recurring monthly allowance: ~100–200 GB bandwidth & 1M–2M requests) | Teams on Fastly wanting load balancing integrated with edge caching and compute |
| **[HAProxy Enterprise](https://www.haproxy.com/enterprise)** | **~$21M–$23M** est. revenue (HAProxy Technologies, private) | **$0.35/hour** on Azure (+ infra costs) or annual per-instance subscription | **7-day** free trial on AWS Marketplace (full enterprise features, no throughput caps) | Organizations wanting high-performance HAProxy with GSLB and 24/7 support |



## 🛠️ Open-Source GitHub Projects

- **[Caddy](https://github.com/caddyserver/caddy)** [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  **Extensible, memory-safe reverse proxy & load balancer with automatic HTTPS**—supports active/passive health checks, weighted/round-robin/least-conn policies, and dynamic JSON config API. **Best for**: modern teams wanting zero-config TLS and clean reverse-proxy load balancing.

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  **Cloud-native application proxy and ingress controller**—automatically discovers services (Kubernetes, Docker, Consul) and routes HTTP/TCP/UDP traffic with health checks, weighted load balancing, and middleware. **Best for**: containerized and Kubernetes environments needing dynamic service discovery.

- **[NGINX (open source)](https://github.com/nginx/nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  **Open-source reverse proxy and load balancer**—HTTP/TCP/UDP load balancing, caching, SSL termination, and basic health checks. **Active health checks**: **not included in open-source NGINX**—requires NGINX Plus. **Best for**: teams wanting a proven, lightweight reverse proxy for local load balancing—accepting that active health checks and advanced monitoring require the commercial edition.

- **[Envoy Proxy](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  **High-performance C++ edge and service proxy**—built for cloud-native architectures with advanced L7 load balancing, circuit breaking, outlier detection, and xDS dynamic configuration. **Best for**: service meshes and distributed microservices needing fine-grained traffic control.

- **[CoreDNS](https://github.com/coredns/coredns)** [![GitHub_Stars](https://img.shields.io/github/stars/coredns/coredns?style=social&color=white)](https://github.com/coredns/coredns/stargazers)  
  **DNS server with plugin-based architecture**—can be extended for GSLB-style routing using plugins like `health`, `loadbalance`, and custom middleware. **Best for**: teams wanting to build custom DNS-based global load balancing on open-source infrastructure—accepting that you must implement health-check logic and geo-routing yourself.

- **[HAProxy (open source)](https://github.com/haproxy/haproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers)  
  **The world's fastest and most widely used software load balancer**—high-performance TCP/HTTP load balancing, SSL/TLS termination, content switching, and health checks. **GSLB**: **not included in the open-source edition**—requires HAProxy Enterprise. **High availability**: VRRP keepalived integration for active-passive failover. **Best for**: teams wanting the most performant open-source proxy for local load balancing—accepting that GSLB, WAF, and enterprise support require the commercial edition.

- **[Keepalived](https://github.com/acassen/keepalived)** [![GitHub_Stars](https://img.shields.io/github/stars/acassen/keepalived?style=social&color=white)](https://github.com/acassen/keepalived/stargazers)  
  **VRRP implementation for Linux**—provides high availability and failover for load balancers and services, plus LVS (IPVS) health checking. **Best for**: teams building HA load balancer pairs with open-source tools—often paired with HAProxy or NGINX.

- **[PowerDNS](https://github.com/PowerDNS/pdns)** [![GitHub_Stars](https://img.shields.io/github/stars/PowerDNS/pdns?style=social&color=white)](https://github.com/PowerDNS/pdns/stargazers)  
  **Authoritative DNS server with scripting capabilities**—can be combined with GeoIP backends and health-check scripts for custom GSLB. **Best for**: teams wanting a programmable DNS foundation for custom global traffic management—accepting that GSLB logic is built on top, not built in.

- **[gobetween](https://github.com/yyyar/gobetween)** [![GitHub_Stars](https://img.shields.io/github/stars/yyyar/gobetween?style=social&color=white)](https://github.com/yyyar/gobetween/stargazers)  
  **Modern, minimalist L4 TCP/UDP load balancer in Go**—supports dynamic service discovery, health checks, and REST API configuration. **Best for**: lightweight TCP/UDP load balancing without heavy operational overhead.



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


## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Global-Load-Balancing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Global-Load-Balancing&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Global Load Balancing**! 🙏 If you find this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
