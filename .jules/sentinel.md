## 2024-06-19 - Missing Subresource Integrity (SRI) on CDN Dependencies
**Vulnerability:** CDN dependencies for Bootstrap (CSS and JS) were included without `integrity` attributes.
**Learning:** This is a supply chain vulnerability. If the CDN is compromised, malicious code could be injected into the site without being detected by the client.
**Prevention:** Always generate and include `integrity` and `crossorigin` attributes when loading external resources via CDN.
