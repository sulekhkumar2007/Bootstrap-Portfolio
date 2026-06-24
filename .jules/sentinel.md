## 2024-06-24 - Missing Subresource Integrity (SRI) on CDN Links
**Vulnerability:** CDN links for Bootstrap CSS and JS were missing Subresource Integrity (SRI) attributes (`integrity` and `crossorigin="anonymous"`).
**Learning:** In a plain HTML project relying on external CDNs, it's easy to overlook SRI. If the CDN is compromised, malicious code could be injected into the website.
**Prevention:** Always include `integrity` and `crossorigin` attributes when including third-party scripts or stylesheets via CDN. Use tools like `openssl dgst -sha384 -binary | openssl base64 -A` or online SRI hash generators to create the hashes.
