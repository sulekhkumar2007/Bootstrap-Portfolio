## 2024-06-14 - Missing Form Label Associations
**Learning:** Even simple landing pages often miss basic form label associations (for/id attributes) and helpful placeholders. Without explicit associations, screen readers cannot properly announce the form fields, causing a poor accessibility experience.
**Action:** Always verify that `<label>` tags use the `for` attribute pointing to the correct input `id`, and consider adding `placeholder` attributes for extra guidance.
