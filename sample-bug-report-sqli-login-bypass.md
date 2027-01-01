# Security & QA Finding Report (Portfolio Sample — Practice Lab)

> Note: This report documents a controlled **PortSwigger Web Security Academy** lab exercise to demonstrate professional bug-reporting format for authorized pre-launch audits.

## Finding #3: Authentication Bypass via SQL Injection on Login
- **Severity:** Critical *(Full administrator login bypass without knowing the password)*
- **Category:** OWASP A03:2021 (Injection) / A07:2021 (Auth Failures) / CWE-89 (SQL Injection)
- **Affected Endpoint:** `POST /login`
- **Status:** Confirmed (Lab Environment)

### 1. Summary
The login query concatenated raw user input directly into a SQL statement without parameterization. By inserting a SQL quote and comment marker (`administrator'--`) in the `username` field, the password validation clause was commented out, allowing full login as `administrator` with any dummy password.

### 2. Steps to Reproduce
1. Navigate to the **Login** (`My account`) page.
2. Enter `administrator'--` in the **Username** field.
3. Enter any dummy value (e.g., `abc`) in the **Password** field.
4. Click **Log in** — authenticated administrator session is granted.

### 3. Underlying Cause (Unsafe Query Example)
```sql
-- Resulting query executed by the backend:
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'abc'
```

### 4. Impact
Any unauthenticated attacker can bypass login checks to access administrator accounts, exposing user data, configuration settings, and potentially the entire database.

### 5. Recommended Fix
- Replace string concatenation with **parameterized queries / prepared statements** on every database query.
- Hash passwords using **bcrypt / Argon2** and verify securely server-side.
- Add rate limiting, lockout protection, and MFA for admin accounts.

### 6. Retest Checklist
- [ ] Entering `administrator'--` returns a generic `"Invalid username or password"` error.
- [ ] Admin login requires valid credentials (and MFA if enabled).
