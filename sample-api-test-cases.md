# Sample Manual & API Test Cases (Portfolio Sample)

> Target format: Pre-Launch QA + Basic API Security Sanity Check (authorized test/staging accounts only).

| ID | Test Case | Endpoint / Area | What to Send / Do | Expected Result | Status |
|---|---|---|---|---|---|
| TC-01 | Login with valid credentials | `POST /login` | Valid email + password | `200 OK` / session cookie or token issued | Template |
| TC-02 | Login with invalid password | `POST /login` | Valid email + wrong password | `401 Unauthorized`, generic error | Template |
| TC-03 | Empty / wrong form input | `POST /register` | Blank email, invalid phone, huge text | `400 Bad Request` with clean error | Template |
| TC-04 | Protected API without login | `GET /my-account` | Remove `Cookie` / `Authorization` header | `401 Unauthorized` (or login redirect) | Template |
| TC-05 | Logout invalidates session | `POST /logout` + `GET /me` | Reuse old token/cookie after logout | `401 Unauthorized` | Template |
| TC-06 | Horizontal Access Control (IDOR) | `GET /my-account?id=B` | Account A token asking for Account B ID | `403 Forbidden` (no data leak) | Template |
| TC-07 | Vertical Privilege Escalation | `GET /admin` | Standard user session | `403 Forbidden` | Template |
| TC-08 | Mass Assignment check | `POST /my-account/change-email` | Add `"roleid": 2` / `"isAdmin": true` | Extra field ignored; role unchanged | Template |
| TC-09 | Invalid file upload check | `POST /upload` | Upload harmless `.html` / `.txt` | Rejected (`400`/`415`) | Template |
| TC-10 | Error & header hygiene | Any API response | Invalid ID (`'`, `-1`, `abc`) + headers | No SQL/stack trace; basic headers set | Template |
