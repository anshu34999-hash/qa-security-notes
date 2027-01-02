# Security & QA Finding Report (Portfolio Sample — Practice Lab)

> Note: This report documents a controlled **PortSwigger Web Security Academy** lab exercise to demonstrate professional bug-reporting format for authorized pre-launch audits.

## Finding #4: Stored Cross-Site Scripting (XSS) in Comment Field
- **Severity:** High *(Executes automatically in every visitor's and admin's browser)*
- **Category:** OWASP A03:2021 (Injection) / CWE-79 (Stored XSS)
- **Affected Area:** Blog post comment submission & display page
- **Status:** Confirmed (Lab Environment)

### 1. Summary
User-supplied content in the comment field was saved to the database and rendered directly into the HTML page without output encoding or sanitization. Submitting `<script>alert(1)</script>` caused arbitrary JavaScript to execute automatically for every subsequent viewer.

### 2. Steps to Reproduce
1. Open any blog post with a comment form.
2. Submit a harmless test comment containing `<script>alert(1)</script>` in the **Comment** field.
3. Reload the blog post page (or visit as another user).
4. Observe the JavaScript `alert(1)` dialog executing immediately on page load.

### 3. Proof of Concept (Safe Non-Destructive Marker)
```html
<script>alert(1)</script>
```
*(In authorized client audits, only harmless markers like `alert(1)` or `alert(document.domain)` are used — never cookie-stealing payloads.)*

### 4. Impact
If exploited on a live application, attackers could hijack user/admin sessions (if `HttpOnly` is missing), display fake login overlays on the real domain, perform unauthorized actions on a victim's behalf, or redirect users to phishing pages.

### 5. Recommended Fix
- Apply **context-aware output encoding / HTML escaping** before rendering any user-generated text (`<` -> `&lt;`, `>` -> `&gt;`, `"` -> `&quot;`, `'` -> `&#39;`).
- If rich HTML is required, sanitize strictly using a trusted allow-list library (e.g., **DOMPurify**).
- Add a **Content-Security-Policy (`CSP`)** header and set **`HttpOnly`**, **`Secure`**, and **`SameSite`** flags on session cookies.

### 6. Retest Checklist
- [ ] `<script>alert(1)</script>` renders harmlessly as plain text (no popup).
- [ ] Attribute/event-handler variations (`" autofocus onfocus="alert(1)`) are properly escaped.
