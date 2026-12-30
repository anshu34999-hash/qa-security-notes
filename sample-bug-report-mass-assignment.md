# Security & QA Finding Report (Portfolio Sample — Practice Lab)

> Note: This report documents a controlled PortSwigger Web Security Academy lab exercise to demonstrate professional bug-reporting format for authorized pre-launch audits.

## Finding #1: Privilege Escalation via Mass Assignment on Profile Email Update
- **Severity:** High
- **Category:** OWASP A01:2021 (Broken Access Control) / API3:2023 (BOPLA) / CWE-915
- **Affected Endpoint:** `POST /my-account/change-email`
- **Status:** Confirmed (Lab Environment)

### 1. Summary
[Apne shabdon mein 2 lines: email update API ne extra JSON field roleid ko bina validation update kar diya, jisse normal user admin ban gaya.]

### 2. Steps to Reproduce
1. Log in as a normal user (`wiener` / `peter`).
2. Go to **My Account** and update the email address.
3. Open **Burp Suite -> Proxy -> HTTP history** and find `POST /my-account/change-email`.
4. Send the request to **Repeater**.
5. Add `"roleid": 2` inside the JSON body (with a comma after the email line).
6. Click **Send** and verify the response shows `"roleid": 2`.
7. Open `/admin` in the browser — full admin panel is now accessible.

### 3. Proof of Concept (Request Snippet)
```http
POST /my-account/change-email HTTP/2
Host: <lab-id>.web-security-academy.net
Content-Type: application/json
Cookie: session=<redacted>

{
  "email": "test@test.com",
  "roleid": 2
}
```

### 4. Impact
[Apne shabdon mein 2 lines: real app mein koi bhi normal user admin ban kar dusron ka data dekh, badal, ya delete kar sakta hai.]

### 5. Recommended Fix
- Use a strict **allow-list** on every update API (`/change-email` should accept only `email`).
- Never auto-bind raw client JSON directly to database/user models.
- Lock sensitive fields (`roleid`, `isAdmin`, `verified`, `balance`, `plan`) to server-side admin workflows only.

### 6. Retest Checklist
- [ ] Sending `"roleid": 2` does not change user role in response or DB.
- [ ] Normal users opening `/admin` receive `403 Forbidden`.
