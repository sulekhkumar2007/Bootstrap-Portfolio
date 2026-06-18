## 2024-06-18 - Added Subresource Integrity (SRI) for Bootstrap CDN assets
**Vulnerability:** Bootstrap CSS and JS CDN links lacked `integrity` and `crossorigin` attributes, which could allow a compromised CDN to serve malicious scripts to users.
**Learning:** Default HTML snippets or copy-pasted code from older tutorials often omit SRI hashes.
**Prevention:** Always ensure that external scripts and stylesheets loaded from CDNs include the appropriate `integrity` hash and `crossorigin="anonymous"` attribute to verify the downloaded content.
