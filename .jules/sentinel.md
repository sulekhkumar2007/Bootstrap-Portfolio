## 2024-05-24 - Missing Subresource Integrity (SRI) on CDN links
**Vulnerability:** External CSS and JS files from jsDelivr CDN were loaded without `integrity` hashes.
**Learning:** This exposes the application to supply chain attacks. If the CDN is compromised and serves malicious code, the browser would execute it.
**Prevention:** Always include `integrity` and `crossorigin="anonymous"` attributes when loading external scripts or stylesheets from CDNs.
