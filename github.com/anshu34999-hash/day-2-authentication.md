# Day 2 — Authentication Vulnerabilities (3 Solved Labs)

> Practice notes from **PortSwigger Web Security Academy** controlled labs. All testing techniques are strictly for **authorized, written-permission testing only**.

---

## Lab 1 — Username Enumeration via Different Responses
- **Official Name:** Username Enumeration (`CWE-204`) + Missing Brute-Force Protection (`CWE-307`) / OWASP `A07:2021`
- **Saral Naam:** Alag error message se asli username pakadna + bina limit ke password try karna
- **Burp Intruder Steps:**
  1. `POST /login` -> Right-click -> `Send to Intruder` (`Sniper` attack).
  2. `username=§admin§&password=admin` -> Load candidate usernames -> `Start attack`.
  3. Sort **`Length`** column -> 1 row with different response length = valid username (`alabama`).
  4. Replace username -> `password=§admin§` -> Load candidate passwords -> `Start attack`.
  5. Row with **`Status code: 302`** = valid password (`mom`).
- **Fix:**
  - Always return a single generic error message (`"Invalid username or password"`) with identical length and response timing.
  - Add rate limiting, progressive delays / temporary account lockout, and MFA.

---

## Lab 2 — 2FA Simple Bypass (Forced Browsing)
- **Official Name:** Authentication / 2FA Bypass (`CWE-288` / `CWE-305`) — Missing Multi-Step State Check (OWASP `A07:2021`)
- **Saral Naam:** Password daalne ke baad OTP screen skip karke seedha account/dashboard URL khol dena
- **Steps:**
  1. Own account (`wiener:peter`) se normal login + OTP poora karke post-login URL note karo (`/my-account`).
  2. Logout -> Victim (`carlos:montoya`) se login -> `/login2` (OTP page) aate hi ruk jao.
  3. OTP mat daalo — address bar mein seedha `/my-account` type karke Enter (ya Burp Repeater `GET /my-account`).
  4. Bina OTP verification ke account page open -> Solved!
- **Common Post-Login Endpoints (Authorized Audits Only):** `/my-account`, `/account`, `/profile`, `/dashboard`, `/home`, `/app`, `/app/home`, `/settings`, `/billing`, `/orders`, `/portal`, `/admin`, `/console`
- **Endpoint Sources:** Test account normal walkthrough + Burp `Target -> Site map` + `.js` files + `SecLists` (`Discovery/Web-Content/common.txt`).
- **Fix:** Issue only a **temporary pre-2FA session** after password login. Grant full authenticated session only after server-side OTP verification succeeds.

---

## Lab 3 — Password Reset Broken Logic (Account Takeover)
- **Official Name:** Weak Password Recovery / Broken Reset Logic (`CWE-640` / OWASP `A07:2021`) — Account Takeover (ATO)
- **Saral Naam:** Apne reset link se kisi aur user (`carlos`) ka password badal dena
- **Burp Intercept Steps:**
  1. `Forgot password` -> `wiener` -> Email client se fresh reset link open karo.
  2. New password bharo (e.g., `123456`).
  3. `Submit` dabane se pehle Burp `Intercept is on` -> `Submit`.
  4. POST body mein `username=wiener` ko `username=carlos` badlo (token `wiener` wala hi rehne do) -> `Forward` -> `Intercept is off`.
  5. `carlos:123456` se login -> Account Takeover Confirmed!
- **Real Audit Check (2 Test Accounts):** Request reset link for Account A -> swap `username`/`email`/`user_id` to Account B during submission.
- **Fix:** Map reset tokens directly to a **specific `user_id` in the backend DB**. Never trust `username`/`email` from the client request during password reset. Make tokens random, single-use, and short-lived.
