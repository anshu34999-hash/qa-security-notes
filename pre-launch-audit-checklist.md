# Authorized Pre-Launch QA & Basic Security Audit Checklist

> **Rule #0 (Mandatory):** Start only after receiving **written permission**, target staging/test URL, and **2 test accounts** (Account A & Account B). No DoS, no brute-force flooding, no real customer data access.

---

## 1. Functional & UX QA
- [ ] Mobile + Desktop layout check (no overlap, clipped text, or broken nav)
- [ ] All links, buttons, CTAs, and navigation menus work (no 404s)
- [ ] Signup, Login, Logout, Forgot Password, and OTP/email flows work end-to-end
- [ ] Form validation: empty input, wrong email/phone, very long text, double-click submit
- [ ] Browser DevTools Console has no critical JS errors; Network tab has no unexpected `4xx`/`5xx` calls
- [ ] Checkout / pricing flows (*test mode only*) behave accurately and reject negative/zero quantities

## 2. Authentication & Session Checks
- [ ] Protected pages/APIs require valid authentication (no unauthenticated access)
- [ ] Logout invalidates session/token (cannot reuse logged-out cookie/token)
- [ ] JWT/cookies do not expose sensitive secrets; check `HttpOnly`, `Secure`, `SameSite` flags
- [ ] Login / password-reset / OTP flows show rate-limit / lockout protection (note presence; do not flood)

## 3. Access Control & API Checks (2 Test Accounts)
- [ ] **Horizontal (IDOR/BOLA):** Account A cannot view, edit, or delete Account B's profile/orders/files by changing IDs
- [ ] **Vertical (Privilege):** Standard user cannot access `/admin` or admin APIs
- [ ] **Mass Assignment (BOPLA):** Update endpoints reject extra fields (`role`, `roleid`, `isAdmin`, `verified`, `balance`, `plan`)
- [ ] Responses return only required fields (no extra PII, password hashes, or internal debug fields)

## 4. Data Leaks & Frontend Hygiene
- [ ] HTML source / `.js` bundles checked for hardcoded API keys, secrets, internal URLs, or sensitive dev comments
- [ ] `/robots.txt`, `/sitemap.xml`, `/api-docs`, `/swagger` checked for unintended internal disclosures
- [ ] Error messages do not leak raw SQL queries, stack traces, or server file paths

## 5. File Uploads & Input Sanity (Safe Test Payloads Only)
- [ ] File upload validates allowed extensions, MIME type, and max file size (blocks `.html`, `.svg`, `.exe`, etc.)
- [ ] Uploaded files cannot execute scripts when opened in browser
- [ ] Basic non-destructive input reflection check (HTML/JS encoding sanity)

## 6. Basic Security Headers & Transport Config
- [ ] HTTPS enforced (HTTP redirects to HTTPS; no mixed content)
- [ ] Security headers reviewed: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`
- [ ] CORS does not blindly reflect arbitrary origins with `Access-Control-Allow-Credentials: true`

## 7. Deliverables Handed to Client
- [ ] Clean PDF report (Severity + Steps + PoC + Exact Fix)
- [ ] 3–5 min screen-recorded walkthrough video
- [ ] 1 free retest (within 7 days of fixes)
