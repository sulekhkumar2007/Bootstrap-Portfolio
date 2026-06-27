## 2024-06-27 - Missing Client-Side Input Validation
**Vulnerability:** Contact forms lacked basic input validation (`required`) and length limits (`maxlength`).
**Learning:** Static HTML forms often miss client-side constraints, allowing excessively large inputs to be submitted, which can lead to client-side resource exhaustion or downstream issues if processed later.
**Prevention:** Always include `required` and `maxlength` attributes on HTML form fields to provide a first layer of defense and enforce expected input shapes.
