day - 1 test 1 

# Day 1 — Broken Access Control (Unprotected Admin Panel)

## 1. Vulnerability Ka Naam
- **Official Name:** Broken Access Control — Unprotected Admin Functionality (CWE-284 / CWE-306 / OWASP Top 10: A01)
- **Related Issue:** Information Disclosure via `robots.txt` (Info/Low)
- **Saral Naam:** **Bina taale (login/role check) ka Admin Page** — URL pata chalte hi koi bhi seedha admin action kar sakta hai.
- **Root Cause:** Security by obscurity (developer ne URL chhupaya par backend par auth/role check nahi lagaya).
- **Fix:** Har admin endpoint par **server-side authentication + role check** (`role == admin`, warna `401/403 Forbidden`). Sensitive paths `robots.txt` mein mat daalo.

## 2. Lab #1 Summary
- **Lab:** Unprotected admin functionality
- **Kahan Mila:** `/robots.txt` -> `Disallow: /administrator-panel`
- **Important Lesson:** `Disallow` sirf Googlebot ke liye polite request hai, security lock nahi!
- **Impact:** Koi bhi bina login ke `carlos` user ko delete kar sakta tha (High/Critical).

## 3. Common Sensitive Endpoints (Authorized Testing Only)
- **Public Info Files:** `/robots.txt`, `/sitemap.xml`, `/.well-known/security.txt`, `/.well-known/openid-configuration`
- **Admin Panels:** `/admin`, `/administrator`, `/administrator-panel`, `/admin-panel`, `/admin/login`, `/dashboard`, `/manage`, `/panel`, `/cpanel`, `/wp-admin`, `/console`, `/internal`
- **API & Docs:** `/api`, `/api/v1`, `/api/admin`, `/api-docs`, `/swagger`, `/swagger-ui.html`, `/openapi.json`, `/graphql`, `/health`, `/status`, `/metrics`, `/debug`
- **Hidden JS/HTML Places:** `Ctrl+U` (View Source), `.js` files, Burp **Target -> Site map**, Burp **Proxy -> HTTP history**

## 4. Wordlists & Reference Sources (SecLists aur Alternatives)
- **SecLists** (`github.com/danielmiessler/SecLists`) -> `Discovery/Web-Content/` (most popular)
- **Assetnote Wordlists** (`wordlists.assetnote.io`) -> modern web & API routes
- **Commonspeak2** (`github.com/assetnote/commonspeak2-wordlists`) -> tech-stack based paths
- **FuzzDB** (`github.com/fuzzdb-project/fuzzdb`) -> classic discovery & testing lists
- **PayloadsAllTheThings** (`github.com/swisskyrepo/PayloadsAllTheThings`) -> vulnerability checklists + remediation notes
- *(Reminder: Wordlist discovery sirf **written permission / authorized scope** mein hi chalani hai.)*


day 1 test 2 
# Lab 2 — Unprotected admin functionality with unpredictable URL

- **Naam:** Broken Access Control (OWASP A01) + Client-Side Secret URL Leak
- **Saral Bhasha:** Random admin URL guess nahi hota tha, par developer ne usse website ke HTML/JS code mein hi bhej diya — aur backend pe admin login check bhi nahi lagaya.
- **Kaise Mila:** `GET /` ke Response (Browser `Ctrl+U` ya Burp `HTTP history`) mein `admin` search karke.
- **Fix:** Admin URL frontend JS mein mat bhejo + backend pe `role == admin` check lagao.   
Hidden Endpoints / Routes: api/, /v1/, /v2/, internal, dashboard, staging, debug, swagger, graphql
Auth & Role Logic: isAdmin, role, permission, auth, token, jwt, bearer
Hardcoded Secrets / API Keys (Pre-launch audits ka goldmine!): api_key, apikey, secret, password, client_secret, firebase, aws, AIza, sk_
Sensitive Actions / Features: delete, upload, export, download, reset, config, backup, env
Developer Comments & Notes: <!--, TODO, FIXME, test, localhost, temp (kai baar dev galti se test accounts ya internal URL comment mein chhod dete hain!)

test 3 
# Lab 3 — User role controlled by request parameter

- **Vulnerability Name:** Broken Access Control (OWASP A01) — Client-Side / Forgeable Cookie Role Check (CWE-284 / CWE-565)
- **Saral Naam:** Cookie Badal Kar Admin Banna
- **Bug Kaise Hua:** Server ne admin check karne ke liye editable cookie (`Admin=false`) par bharosa kiya. Isko `true` karte hi admin access mil gaya.
- **Browser Se Steps:** `wiener:peter` se login -> `F12` -> `Application` -> `Cookies` -> lab URL select karo -> `Admin` ki value `false` se `true` karo -> `/admin` refresh karke `carlos` delete karo.
- **Burp Suite Se Steps:**
  - *Repeater:* `Proxy -> HTTP history` -> `GET /admin` par right-click -> `Send to Repeater` -> `Cookie:` mein `Admin=false` ko `Admin=true` -> `Send` -> Response mein `carlos` delete link dekho -> first line `GET /admin/delete?username=carlos HTTP/2` -> `Send` (`302 Found` = Solved).
  - *Intercept:* `Intercept is on` -> browser mein `/admin` kholo -> `Admin=false` ko `Admin=true` -> `Forward` (baad mein `Intercept is off`).
- **Fix:** User ka role kabhi cookie ya client parameter se mat check karo — hamesha **server-side session / database** se verify karo.


test 4 
# Lab 4 — User role can be modified in user profile

- **Vulnerability Name:** Mass Assignment (CWE-915) / Over-Posting / OWASP API Top 10: BOPLA (API3:2023)
- **Saral Naam:** Lazy backend code ki wajah se extra JSON field bhej kar Admin/privilege badalna
- **Kaise Mila:** `POST /my-account/change-email` ke JSON Response mein `"roleid": 1` dikha.
- **Burp Steps:** Login (`wiener:peter`) -> Email update -> `HTTP history` -> `POST /my-account/change-email` -> `Send to Repeater` -> body mein `"roleid":2` add (comma `,` dhyan se!) -> `Send` -> `/admin` refresh -> `carlos` delete.
- **Common Fields to Test (Authorized Audits Only):** `role`, `roleid`, `isAdmin`, `is_admin`, `permissions`, `verified`, `is_verified`, `balance`, `credit`, `discount`, `price`, `plan`, `status`, `tier`
- **Discovery & Checklist Sources (Free):**
  - App ke apne JSON Responses (`GET /me`, `GET /profile`, update APIs) + `/api-docs`, `/openapi.json`
  - SecLists (`github.com/danielmiessler/SecLists` -> `burp-parameter-names.txt`)
  - Burp `Param Miner` extension / `Arjun` (authorized scope only)
  - OWASP WSTG (Web Audit Checklist) & OWASP API Security Top 10
  - PayloadsAllTheThings (`github.com/swisskyrepo/PayloadsAllTheThings`) — examples & checklists
  - OWASP Cheat Sheet Series (`cheatsheetseries.owasp.org`) — developer fixes
- **Fix:** Har endpoint par strict **allow-list** (sirf allowed fields jaise `email` hi accept karo; `roleid`, `isAdmin`, `balance` kabhi auto-update mat hone do).      
