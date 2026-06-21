## 2024-06-21 - Missing Subresource Integrity (SRI) on CDN Assets
**Vulnerability:** External CSS and JS assets from CDNs (`bootstrap.min.css`, `bootstrap.bundle.min.js`) were loaded without Subresource Integrity (SRI) checks.
**Learning:** This exposes the application to supply-chain attacks. If the CDN is compromised and the files are replaced with malicious versions, the browser would execute them without question.
**Prevention:** Always include `integrity` and `crossorigin="anonymous"` attributes when loading third-party scripts and stylesheets from a CDN. Use tools like `openssl` to generate the correct base64-encoded SHA384 hashes for these resources.
