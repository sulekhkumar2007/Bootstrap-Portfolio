## 2026-06-22 - Missing Subresource Integrity (SRI) on CDN links
**Vulnerability:** Found Bootstrap 5 CSS and JS assets being loaded from an external CDN (`cdn.jsdelivr.net`) without Subresource Integrity (`integrity`) or `crossorigin` attributes.
**Learning:** In a static HTML project with no build process, pulling assets directly from a CDN introduces a supply-chain risk. If the CDN is compromised, malicious code could be injected into the site directly bypassing the main server entirely.
**Prevention:** Always append Subresource Integrity (SRI) attributes (`integrity="<hash>" crossorigin="anonymous"`) when importing third-party dependencies from a CDN. Use tools like `openssl` to generate a `sha384` hash of the exact file you are loading.
