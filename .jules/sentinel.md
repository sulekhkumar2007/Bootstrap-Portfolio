## 2024-06-20 - Missing Subresource Integrity (SRI) on CDN Links
**Vulnerability:** CDN links for Bootstrap CSS and JS were missing Subresource Integrity (SRI) attributes, making the site vulnerable to supply chain attacks if the CDN is compromised.
**Learning:** Third-party assets loaded via CDNs implicitly trust the source. Without SRI, a compromised CDN can serve malicious code (e.g., XSS) to all users.
**Prevention:** Always include `integrity` and `crossorigin="anonymous"` attributes for third-party scripts and stylesheets loaded from external sources (CDNs).
