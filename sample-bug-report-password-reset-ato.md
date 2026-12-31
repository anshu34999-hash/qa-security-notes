# Security & QA Finding Report (Portfolio Sample — Practice Lab)

> Note: This report documents a controlled **PortSwigger Web Security Academy** lab exercise to demonstrate professional bug-reporting format for authorized pre-launch audits.

## Finding #2: Account Takeover via Broken Password Reset Logic
- **Severity:** Critical / High *(Full takeover of any user account knowing only their username/email)*
- **Category:** OWASP A07:2021 (Identification & Authentication Failures) / CWE-640 (Weak Password Recovery)
- **Affected Endpoint:** `POST /forgot-password`
- **Status:** Confirmed (Lab Environment)

### 1. Summary
During the final step of the password-reset flow, the server validated that the reset token existed, but failed to verify that the submitted `username` matched the owner of that token. By reusing a legitimate reset token for Account A and changing `username` to Account B, an attacker could reset Account B's password without access to their email inbox.

### 2. Steps to Reproduce
1. Request a password reset link for your own account (`wiener`) via **Forgot password?**.
2. Open the fresh reset link from the email client and enter a new password.
3. Enable **Burp Suite -> Proxy -> Intercept** before clicking **Submit**.
4. In the intercepted `POST /forgot-password` body, keep the valid token for `wiener`, and replace `username=wiener` with `username=carlos`.
5. Forward the request and disable Intercept.
6. Log in using `carlos` and the newly set password — full account takeover confirmed.

### 3. Proof of Concept (Sanitized Request)
```http
POST /forgot-password HTTP/2
Host: <lab-id>.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

temp-forgot-password-token=<wiener-token-redacted>&username=carlos&new-password-1=<new-pass>&new-password-2=<new-pass>
```

### 4. Impact
Any user account (including administrators, if usernames/emails are known or guessable) can be taken over without victim interaction or email access, leading to full data breach and unauthorized actions.

### 5. Recommended Fix
- Store password-reset tokens mapped strictly to a **specific `user_id`** on the server (database/cache).
- On reset submission, **ignore client-supplied `username`/`email`** and update only the user bound to the validated token.
- Enforce cryptographically random, **single-use**, short-expiry tokens (e.g., 15–30 minutes), and invalidate all existing sessions after password change.

### 6. Retest Checklist
- [ ] Swapping `username` to Account B with Account A's token is rejected (does not change Account B's password).
- [ ] Reusing the same token a second time fails (`400`/`403`).
