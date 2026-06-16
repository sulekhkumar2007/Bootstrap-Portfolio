## 2026-06-16 - [Subresource Integrity]
**Vulnerability:** External CDN dependencies lacked Subresource Integrity (SRI) attributes.
**Learning:** By not including SRI attributes, a compromised CDN could serve malicious files, exposing the application to XSS or data theft.
**Prevention:** Always include `integrity` and `crossorigin="anonymous"` attributes when fetching resources from external CDNs.
