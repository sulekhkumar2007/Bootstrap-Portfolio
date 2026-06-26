## 2024-06-26 - Added Subresource Integrity (SRI) for Bootstrap CDN
**Vulnerability:** External CDNs for CSS and JS assets were included without integrity checks, allowing a compromised CDN to inject malicious code (supply chain attack).
**Learning:** Bootstrap CDN links did not include SRI hashes which could compromise the static portfolio site.
**Prevention:** Always generate and include `integrity` and `crossorigin="anonymous"` attributes when loading external scripts or stylesheets from third-party CDNs.
