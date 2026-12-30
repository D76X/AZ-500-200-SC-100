[Exam Practice: Microsoft Certified: Designing and Implementing Microsoft Azure Networking Solutions (AZ-700)](https://app.pluralsight.com/assessment-pe/designing-and-implementing-microsoft-azure-networking-solutions-az-700/exam)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q01

Contoso Corporation operates a high-traffic e-commerce platform requiring sophisticated 
caching strategies across `Azure Front Door Premium` for optimal global performance. 
The application serves dynamic content, product catalogs, and user-specific data requiring 
intelligent caching based on query parameters, headers, and content versioning with 
efficient cache invalidation.

Which caching strategy provides the most effective performance optimization implementation?

Select one answer option below.

### OPTION 01
Deploy Azure CDN Standard with basic caching rules for static content only, configure limited cache key customization without query string support, implement basic purging without selective invalidation, and establish simple versioning without automated cache management.

### OPTION 02
Configure Front Door with disabled caching to ensure content freshness, implement origin-only content delivery for dynamic applications, establish manual content updates without caching optimization, and design simplified delivery without performance acceleration features.

### OPTION 03
Deploy basic Front Door caching with uniform cache duration for all content types, configure simple cache key generation without query string consideration, implement manual cache purging through portal interfaces, and establish basic content versioning without automated invalidation.

### OPTION 04
Configure Front Door Premium with query string-based caching for product searches, implement header-based caching for user preferences and localization, establish cache key policies using custom cache keys with query parameter inclusion, and design automated cache purging with versioned content delivery and selective invalidation.

---

## Answer

**OPTION 04**

`Azure Front Door Premium` is the most complete choice because it `supports a tuned caching` design for both static and dynamic, parameterized content. The `cache can be configured by route or Rules Engine` so that product-search results are distinguished by relevant query parameters while irrelevant parameters are excluded or normalized. 

This preserves cache reuse for equivalent requests and avoids serving the wrong search result.

- User preferences and localization must be handled carefully: 
`caching user-specific or sensitive responses is unsafe` because a cached response could be shared between users. 
`Azure Front Door caches only GET responses and should not cache authenticated or user-specific API responses`. 
Cacheable localized or preference-specific content can be separated by locale/preference values 
in the route, URL/query string, or other safe cache inputs rather than caching arbitrary personal data. 

`Rules Engine can also override route caching behavior and control query-string cache-key behavior`.

Versioned URLs and selective cache purges provide controlled invalidation. Updating a static asset's URL 
(for example, `/images/logo.v2.png`) creates a new cache key and avoids depending on purge propagation. 
Purging can still remove all assets or specific paths for emergency updates or incorrect content.

 ---

### Why the other options are incorrect

- **OPTION 01:** Azure CDN Standard is less appropriate than Front Door Premium for this requirement. 
Basic caching rules and limited cache-key customization do not provide the sophisticated, automated 
cache-key and invalidation design required here.

- **OPTION 02:** Disabling caching and always retrieving content from the origin removes the global edge caching 
and dynamic-site acceleration that improve latency and reduce origin load. 
It does not provide a caching strategy.

- **OPTION 03:** A uniform duration and a cache key that ignores query parameters can return or reuse 
the wrong product-search result and cannot distinguish content variants. Manual-only purging is slower 
and less reliable than versioning and automated, selective invalidation.

---

## References

- [Caching - Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-caching)
  - Describes caching by route, cache behavior and duration, query-string behavior, cacheable GET requests, and the warning against caching user-specific data.

- [Caching with Azure Front Door - query string behavior](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/concept-caching)
  - Describes controlling cache keys for requests that contain query strings and configuring included or excluded query-string parameters.

- [Rules Engine for Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/rules-engine)
  - Provides Rules Engine configuration for routing and caching behavior; cache settings in Rules Engine override route settings.

- [Purge Cache for Azure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/cache-purge)
  - Explains full and path-specific cache purging and recommends versioned asset URLs so that updates automatically receive new cache keys.

---

> Refs

[Microsoft Azure Front Door Deep Dive John Savill's Technical Training](https://www.youtube.com/watch?v=DHiZbIks9i0&t=1150s)

[Azure Front Door Resiliency Deep Dive and Architecting for Mission Critical John Savill's Technical Training](https://www.youtube.com/watch?v=ufxFlmjS9dU)  

---