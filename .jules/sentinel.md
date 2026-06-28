## 2026-06-28 - Missing Subresource Integrity (SRI) on CDN links
**Vulnerability:** External CDN links for Bootstrap CSS and JS were missing `integrity` and `crossorigin` attributes.
**Learning:** This static portfolio relies heavily on third-party CDNs without verifying the integrity of the fetched files, making it vulnerable to supply chain attacks if the CDN is compromised.
**Prevention:** Always include Subresource Integrity (SRI) hashes and `crossorigin="anonymous"` when loading resources from third-party CDNs.
