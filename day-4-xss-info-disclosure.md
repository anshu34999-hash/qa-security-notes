# Day 4 — Cross-Site Scripting (XSS) & Info Disclosure (5 Solved Labs)

> Practice notes from **PortSwigger Web Security Academy** controlled labs. **Total Progress: 20 Solved Labs in 4 Days!**

---

## Lab 1 — Reflected XSS into HTML Context
- **Official Name:** Reflected Cross-Site Scripting (`CWE-79` / OWASP `A03:2021`)
- **Saral Naam:** Search/URL input mein `<script>alert(1)</script>` daalne par JS execute hona
- **Impact:** Session hijacking (if `HttpOnly` missing), fake login popup, account actions, phishing redirect.
- **Fix:** Output encoding / HTML escaping + `CSP` header + `HttpOnly` cookie flag.

## Lab 2 — Stored XSS into HTML Context
- **Official Name:** Stored / Persistent XSS (`CWE-79`)
- **Saral Naam:** Comment / Review / Bio / Support-Ticket mein JS DB mein save ho kar **har visitor (even Admin)** ke browser mein chalna
- **Fix:** Output encoding on render + strict HTML sanitization (e.g., DOMPurify) + `CSP` + `HttpOnly`.

## Lab 3 — DOM XSS via `document.write`
- **Official Name:** DOM-Based XSS (`CWE-79`)
- **Source -> Sink:** `location.search` -> `document.write()` *(Server HTML clean hota hai; bug browser JS mein!)*
- **Payload:** `"><svg onload=alert(1)>`
- **Fix:** Avoid `document.write()` / `innerHTML`; use `textContent`, `createElement` + `setAttribute`, and `CSP`.

## Lab 4 — Reflected XSS into Attribute Context (`<>` Encoded)
- **Probe Rule:** Test `test123"'<>` -> jo character unescaped wapas aaye, wahi breakout key hai!
- **Observation:** `value="test123"` mein `< >` encoded the, par `"` open tha.
- **Payload:** `" autofocus onfocus="alert(1)` *(or `" onmouseover="alert(1)`)*
- **Fix:** Context-aware HTML attribute encoding (`"` -> `&quot;`, `'` -> `&#39;`, `<` -> `&lt;`, `>` -> `&gt;`).

## Lab 5 — Information Disclosure in Error Messages
- **Official Name:** Information Exposure Through Error Message (`CWE-209` / OWASP `A05:2021`)
- **Burp Steps:** `GET /product?productId=1` -> `Send to Repeater` -> `productId=example` -> `500 Error` -> Line 40: `Apache Struts 2 2.3.31`!
- **Real Audit Rule:** Har numeric ID parameter par `abc`, `'`, `-1` check karo.
- **Fix:** Production mein `debug = false`, generic error message for users, stack trace only in server logs, keep frameworks updated.

### XSS Reference Sources (Authorized Testing Only)
- PortSwigger XSS Cheat Sheet (`portswigger.net/web-security/cross-site-scripting/cheat-sheet`)
- `PayloadsAllTheThings` -> `XSS Injection`
- `SecLists` -> `Fuzzing/XSS/`
