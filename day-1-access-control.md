# Day 1 — Broken Access Control (4 Solved Labs)

> Practice notes from **PortSwigger Web Security Academy** controlled labs. All wordlist/discovery techniques are strictly for **authorized, written-permission testing only**.

---

## Lab 1 — Unprotected admin functionality
- **Official Name:** Broken Access Control — Unprotected Admin Functionality (`CWE-284` / `CWE-306` / OWASP `A01:2021`)
- **Related Issue:** Information Disclosure via `robots.txt` *(Info/Low)*
- **Saral Naam:** Bina taale (login/role check) ka Admin Page — URL pata chalte hi koi bhi admin action kar sakta hai.
- **Kahan Mila:** `/robots.txt` → `Disallow: /administrator-panel`
- **Important Lesson:** `Disallow` sirf Googlebot ke liye polite request hai, security lock nahi!
- **Root Cause:** Security by obscurity (URL chhupaya, par backend auth/role check nahi lagaya).
- **Impact:** Koi bhi bina login ke `carlos` user ko delete kar sakta tha *(High/Critical)*.
- **Fix:** Har admin endpoint par **server-side authentication + role check** (`role == admin`, warna `401/403 Forbidden`). Sensitive paths `robots.txt` mein mat daalo.

### Common Sensitive Endpoints (Authorized Testing Only)
- **Public Info Files:** `/robots.txt`, `/sitemap.xml`, `/.well-known/security.txt`, `/.well-known/openid-configuration`
- **Admin Panels:** `/admin`, `/administrator`, `/administrator-panel`, `/admin-panel`, `/admin/login`, `/dashboard`, `/manage`, `/panel`, `/cpanel`, `/wp-admin`, `/console`, `/internal`
- **API & Docs:** `/api`, `/api/v1`, `/api/admin`, `/api-docs`, `/swagger`, `/swagger-ui.html`, `/openapi.json`, `/graphql`, `/health`, `/status`, `/metrics`, `/debug`
- **Hidden JS/HTML Places:** `Ctrl+U` (View Source), `.js` files, Burp `Target -> Site map`, Burp `Proxy -> HTTP history`

### Wordlists & Reference Sources
- **SecLists:** `github.com/danielmiessler/SecLists` → `Discovery/Web-Content/`
- **Assetnote Wordlists:** `wordlists.assetnote.io` *(modern web & API routes)*
- **Commonspeak2:** `github.com/assetnote/commonspeak2-wordlists` *(tech-stack based paths)*
- **FuzzDB:** `github.com/fuzzdb-project/fuzzdb` *(classic discovery lists)*
- **PayloadsAllTheThings:** `github.com/swisskyrepo/PayloadsAllTheThings` *(checklists + remediation)*

---

## Lab 2 — Unprotected admin functionality with unpredictable URL
- **Naam:** Broken Access Control (`OWASP A01`) + Client-Side Secret URL Leak
- **Saral Bhasha:** Random admin URL guess nahi hota tha, par developer ne usse HTML/JS code mein bhej diya — aur backend pe admin login check bhi nahi lagaya.
- **Kaise Mila:** `GET /` ke Response (Browser `Ctrl+U` ya Burp `HTTP history` search) mein `admin` search karke.
- **Fix:** Admin URL frontend JS mein mat bhejo + backend pe `role == admin` check lagao.

### Useful Response / JS Search Keywords
- **Hidden Endpoints / Routes:** `api/`, `/v1/`, `/v2/`, `internal`, `dashboard`, `staging`, `debug`, `swagger`, `graphql`
- **Auth & Role Logic:** `isAdmin`, `role`, `permission`, `auth`, `token`, `jwt`, `bearer`
- **Hardcoded Secrets / API Keys:** `api_key`, `apikey`, `secret`, `password`, `client_secret`, `firebase`, `aws`, `AIza`, `sk_`
- **Sensitive Actions / Features:** `delete`, `upload`, `export`, `download`, `reset`, `config`, `backup`, `env`
- **Dev Comments & Notes:** `<!--`, `TODO`, `FIXME`, `test`, `localhost`, `temp`

---

## Lab 3 — User role controlled by request parameter
- **Vulnerability Name:** Broken Access Control (`OWASP A01`) — Forgeable / Client-Side Cookie Role Check (`CWE-284` / `CWE-565`)
- **Saral Naam:** Cookie Badal Kar Admin Banna
- **Bug Kaise Hua:** Server ne admin check karne ke liye editable cookie (`Admin=false`) par bharosa kiya. Isko `true` karte hi admin access mil gaya.
- **Browser Steps:** `wiener:peter` se login → `F12` → `Application` → `Cookies` → lab URL select karo → `Admin` value `false` → `true` → `/admin` refresh karke `carlos` delete karo.
- **Burp Suite Steps:**
  - *Repeater:* `Proxy -> HTTP history` → `GET /admin` right-click → `Send to Repeater` → `Cookie:` mein `Admin=false` → `Admin=true` → `Send` → Response mein `carlos` delete link dekho → `GET /admin/delete?username=carlos HTTP/2` → `Send` (`302 Found` = Solved).
  - *Intercept:* `Intercept is on` → `/admin` kholo → `Admin=false` → `Admin=true` → `Forward` *(baad mein `Intercept is off`)*.
- **Fix:** User role kabhi cookie/client parameter se mat check karo — hamesha **server-side session / database** se verify karo.

---

## Lab 4 — User role can be modified in user profile
- **Vulnerability Name:** Mass Assignment (`CWE-915`) / Over-Posting / OWASP API Top 10: `BOPLA (API3:2023)`
- **Saral Naam:** Lazy backend code ki wajah se extra JSON field bhej kar Admin/privilege badalna
- **Kaise Mila:** `POST /my-account/change-email` ke JSON Response mein `"roleid": 1` dikha.
- **Burp Steps:** Login (`wiener:peter`) → Email update → `HTTP history` → `POST /my-account/change-email` → `Send to Repeater` → body mein `"roleid": 2` add *(comma `,` dhyan se!)* → `Send` → `/admin` refresh → `carlos` delete.
- **Common Fields (Authorized Audits Only):** `role`, `roleid`, `isAdmin`, `is_admin`, `permissions`, `verified`, `is_verified`, `balance`, `credit`, `discount`, `price`, `plan`, `status`, `tier`
- **Discovery & Checklist Sources:**
  - App ke apne JSON Responses (`GET /me`, `GET /profile`, update APIs) + `/api-docs`, `/openapi.json`
  - `SecLists` (`burp-parameter-names.txt`)
  - Burp `Param Miner` extension / `Arjun` *(authorized scope only)*
  - OWASP WSTG & OWASP API Security Top 10
  - `PayloadsAllTheThings` & `cheatsheetseries.owasp.org`
- **Fix:** Har endpoint par strict **allow-list** — sirf allowed fields (e.g., `email`) accept karo; `roleid`, `isAdmin`, `balance` kabhi auto-update mat hone do.
## Lab 5 — User ID controlled by request parameter (IDOR)
- **Vulnerability Name:** Horizontal Privilege Escalation / IDOR (`CWE-639`) / OWASP API1:2023 (`BOLA`)
- **Saral Naam:** URL mein apna ID (`wiener`) badal kar dusre user (`carlos`) ka data dekhna
- **Burp Steps:** `wiener:peter` se login -> `GET /my-account?id=wiener` -> `Send to Repeater` -> `?id=carlos` karke `Send` -> Response se `carlos` ki API key copy -> `Submit solution`.
- **Fix:** URL se aane wale `id` par bharosa mat karo — server-side **session** se logged-in user verify karo (`if requested_id != session.user_id -> 403 Forbidden`).
## Lab 6 — User ID controlled by request parameter, with unpredictable user IDs (GUID Leak + IDOR)
- **Vulnerability Name:** IDOR / BOLA (`CWE-639` / OWASP `API1:2023`) + User ID/GUID Disclosure
- **Saral Naam:** Public page se random UUID uthakar private account page par chipkana
- **Kaise Mila:** Blog author link (`/blogs?userId=<GUID>`) se `carlos` ka GUID mila -> `/my-account?id=<GUID>` mein daala -> `carlos` ki API key mil gayi!
- **Key Lesson:** Sirf random UUID lagane se IDOR nahi rukta (agar UUID kahin bhi public leak ho jaaye).
- **Fix:** (1) Har private API par server-side **ownership check** lagao (`requested_id == session.user_id -> warna 403`). (2) Internal user GUIDs ko public URLs/pages mein expose mat karo.
# Lab 7 — Data Leakage in Redirect Response (302)

- **Official Name:** Broken Access Control (`OWASP A01`) — Execution After Redirect / EAR (`CWE-698` / `CWE-200`)
- **Saral Naam:** Redirect (`302`) bol kar rokna, par `return/exit` bhool jaane ki wajah se private data body mein leak kar dena
- **Burp Steps:** Login (`wiener:peter`) -> `GET /my-account?id=wiener` -> `Send to Repeater` -> `?id=carlos` -> `Send` (`302 Found`) -> redirect follow mat karo -> Response body mein `carlos` ki API key mil jayegi!
- **Real Audit Tip:** `302` redirect dikhne par `Content-Length` dekho — normal redirect chhota hota hai, bada size = leak ho sakta hai!
- **Fix:** Har redirect header ke turant baad **`return;` / `exit();`** lagao (taaki aage ka private code execute hi na ho).
