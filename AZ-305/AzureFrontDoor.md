# Azure Front Door

[Microsoft Azure Front Door Deep Dive John Savill's Technical Training](https://www.youtube.com/watch?v=DHiZbIks9i0)  

[Azure Front Door Resiliency Deep Dive and Architecting for Mission Critical John Savill's Technical Training](https://www.youtube.com/watch?v=ufxFlmjS9dU) 

---

> Refs
[What is Hybrid Cryptography? John Savill's Technical Training](https://www.youtube.com/watch?v=M9MIHR2L67s)  
[Post-quantum support atlas](https://alpha-omega-security.github.io/pq-atlas/)

---

# What is the difference between Azure Front Door and Azure App Gateway? Can they be used together? How?

Both Azure Front Door and Azure Application Gateway are Layer 7 (HTTP/HTTPS) load balancers, 
but they sit at different layers of Azure’s network: 

- Front Door operates globally on Microsoft’s edge network, while 
- Application Gateway operates regionally inside a virtual network (VNet). 

Yes, you can use them together by placing Front Door in front of one or more regional Application Gateways 
to combine global routing/acceleration with deep VNet-level traffic control. 

[1] (https://medium.com/@chathushkaniwantha9/azure-front-door-vs-application-gateway-766840a4bdc2?googsrc=ai-uk), 
[2] (https://www.apps4rent.com/blog/azure-load-balancer-vs-application-gateway/?googsrc=ai-uk), 
[3] (https://www.youtube.com/watch?v=A8ALdExHub0&googsrc=ai-uk), 
[4] (https://www.synextra.co.uk/knowledge-base/azure-front-door-vs-application-gateway/?googsrc=ai-uk)

## Key Differences


| Aspect | Azure Front Door | Azure Application Gateway |
| :--- | :--- | :--- |
| **Scope & placement** | Global service across Microsoft edge locations (anycast routing) | Regional service deployed inside a single Azure VNet |
| **Primary strengths** | Multi-region failover, dynamic site acceleration, caching, edge TLS/WAF | Granular VNet routing, AKS ingress integration, connection draining, tighter backend integration |
| **Protocols & traffic** | Web traffic (HTTP, HTTPS, HTTP/2) | Web traffic plus regional VNet/backend integrations (e.g., `v2` autoscaling/zone redundancy; note V1 retired in April 2026) |
| **WAF & security** | Integrated WAF (Standard/Premium tiers); Premium supports Private Link to origins | Optional WAF on `WAF_v2` SKU; works directly inside regional VNets |
| **Session & probe behavior** | Routes across regional clusters/origins using latency, priority, and weights | Handles regional traffic and backend affinity/draining within the VNet |
| **Billing model** | Profile base fee plus requests and data transfer | Hourly gateway charge plus capacity units (varies by SKU/region) |

For more comparison details, see Azure Front Door vs Application Gateway on Synextra. [1] (https://www.synextra.co.uk/knowledge-base/azure-front-door-vs-application-gateway/?googsrc=ai-uk)

## Can You Use Them Together?

Yes—and it’s a common pattern for multi-region or compliance-heavy apps, 
though you don’t always need both if a single layer covers your requirements. 

Check the `Azure Front Door FAQ` for guidance on deploying Application Gateway behind Front Door 
(and note that Front Door isn't compatible with Azure CDN behind/in front of it). 

[1] (https://learn.microsoft.com/en-us/azure/frontdoor/front-door-faq?googsrc=ai-uk), 
[2] (https://medium.com/@chathushkaniwantha9/azure-front-door-vs-application-gateway-766840a4bdc2?googsrc=ai-uk), 
[3] (https://www.apps4rent.com/blog/azure-load-balancer-vs-application-gateway/?googsrc=ai-uk), 
[4] (https://www.youtube.com/watch?v=A8ALdExHub0&googsrc=ai-uk)

## How to Architect Them Together

1. Route globally at the edge: 
Point your custom DNS/domains to Azure Front Door so users connect to the nearest edge node, 
get caching/acceleration, and hit an initial edge WAF policy. 

[1] (https://techcommunity.microsoft.com/blog/fasttrackforazureblog/combining-aad-app-proxy-with-front-door-and-application-gateway-for-waf/3331650?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/azure/frontdoor/front-door-faq?googsrc=ai-uk), 
[3] (https://medium.com/@chathushkaniwantha9/azure-front-door-vs-application-gateway-766840a4bdc2?googsrc=ai-uk), 
[4] (https://www.synextra.co.uk/knowledge-base/azure-front-door-vs-application-gateway/?googsrc=ai-uk)

2. Fan out to regional gateways: 
Configure Front Door origin groups to point to Application Gateway (v2) instances 
in each target Azure region (for example, routing European users to an EU region and 
North American users to a US region). 

[1] (https://www.youtube.com/watch?v=KxNWJK_Gnl4&googsrc=ai-uk), 
[2] (https://www.apps4rent.com/blog/azure-load-balancer-vs-application-gateway/?googsrc=ai-uk), 
[3] (https://www.youtube.com/watch?v=A8ALdExHub0&googsrc=ai-uk)

3. Handle VNet-level routing & apps: 
Let each Application Gateway handle regional path/host rules, AKS/VM backend pools, connection draining, 
and any regional WAF policies. 

[1] (https://medium.com/@chathushkaniwantha9/azure-front-door-vs-application-gateway-766840a4bdc2?googsrc=ai-uk), 
[2] (https://www.youtube.com/watch?v=KxNWJK_Gnl4&googsrc=ai-uk), 
[3] (https://www.synextra.co.uk/knowledge-base/azure-front-door-vs-application-gateway/?googsrc=ai-uk)

4. Prevent direct-to-origin bypass (crucial): 
Lock down your Application Gateway so it rejects traffic that skips Front Door:

	- Validate Front Door’s X-Azure-FDID header (for example, using a custom rule on WAF_v2).
	- Restrict public IP access where applicable, or use private connectivity options supported by your tier 
    (such as Azure Front Door Premium with Private Link where supported). 
    
    [1] (https://www.apps4rent.com/blog/azure-load-balancer-vs-application-gateway/?googsrc=ai-uk),  
    [2] (https://learn.icrosoft.com/en-us/azure/frontdoor/front-door-faq?googsrc=ai-uk),  
    [3] (https://www.youtube.com/watch?v=KxNWJK_Gnl4&googsrc=ai-uk)  

As a practical note from community threads, engineers on Reddit r/AZURE (multiple users) have pointed out that teams often pair them when they need both edge reach and specific gateway capabilities —like WebSockets, mutual TLS, or Kubernetes ingress patterns—while a single commenter on Microsoft Q&A highlighted the difference in how health probes and session affinity behave across clusters versus 
specific servers. 

[1] (https://www.reddit.com/r/AZURE/comments/16fmzv1/frontdoor_vs_appgateway/?googsrc=ai-uk), 

[2] (https://learn.microsoft.com/en-us/answers/questions/2084399/application-gateway-vs-azure-front-door?googsrc=ai-uk)

---

# What is the difference between Azure Front Door and Azure Traffic Manager? Can they be used together? How?

`Azure Front Door is a Layer 7 reverse proxy, CDN, and WAF for HTTP(S) traffic`, while 
`Azure Traffic Manager is a DNS-based global traffic router` that directs clients straight 
to endpoints.

You can combine them by placing Traffic Manager in front of Azure Front Door for extra failover redundancy. 

[1] (https://learn.microsoft.com/en-us/azure/frontdoor/best-practices?googsrc=ai-uk), 
[2] (https://medium.com/silenttech/azure-traffic-manager-vs-front-door-3ef4e5580cf9?googsrc=ai-uk), 
[3] (https://learn.microsoft.com/en-us/azure/architecture/guide/networking/global-web-applications/overview?googsrc=ai-uk), 
[4] (https://www.m365.fm/learn/course/azure-architecture-professional/azure-front-door-vs-traffic-manager/?googsrc=ai-uk)

### Key Differences

| Dimension | Azure Front Door | Azure Traffic Manager |
| :--- | :--- | :--- |
| **How it routes** | Anycast edge proxy; terminates client connections and opens separate connections to origins | DNS-based (CNAME/answers); clients connect directly to the target endpoint |
| **Traffic & protocols** | Global HTTP(S) (Layer 7) | Global DNS routing; fits non-HTTP(S) endpoints and simple global failover |
| **Edge features** | Caching, compression, TLS offload/managed certs, WAF, path-based routing, session affinity | None (no proxy inspection, caching, TLS termination, or WAF) |
| **Failover behavior** | Fast, proxy-level rerouting across PoPs without waiting on DNS TTLs | Bound by probe intervals, DNS TTL, and client DNS caching |

## Can You Use Them Together? How?

Yes—for mission-critical setups that need an escape hatch if Front Door itself has an outage. 

[1] (https://learn.microsoft.com/en-us/azure/architecture/guide/networking/global-web-applications/overview?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/azure/frontdoor/best-practices?googsrc=ai-uk)

1. Put Traffic Manager in front of Front Door: 
Point your custom domain's CNAME at Traffic Manager so it acts as the top-level router.

2. Define primary and backup paths: 
Use weighted routing to send normal traffic to Front Door, and keep a secondary path 
(such as another router, Azure Application Gateway, or a partner CDN) ready.

3. Control failover carefully: 
Microsoft's Global Routing Redundancy guidance recommends turning off Traffic Manager endpoint 
monitoring in this pattern and using explicit procedures to switch traffic when the primary path goes down.

4. Lock down origins: 
Restrict your origins so they only accept traffic coming through Front Door (when using Front Door's edge features). 

[1] (https://learn.microsoft.com/en-us/azure/frontdoor/best-practices?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/azure/architecture/guide/networking/global-web-applications/overview?googsrc=ai-uk)

- One rule to avoid: 
`Don't put Traffic Manager behind Azure Front Door`. 
For most apps, picking one is simpler—check the Azure Front Door Best Practices guide and 
the Azure Load Balancing Options overview before adding extra DNS hops. 

[1] (https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview?googsrc=ai-uk), 
[2] (https://learn.microsoft.com/en-us/azure/frontdoor/best-practices?googsrc=ai-uk), 
[3] (https://azuredown.com/guides/azure-traffic-manager-front-door?googsrc=ai-uk)

---