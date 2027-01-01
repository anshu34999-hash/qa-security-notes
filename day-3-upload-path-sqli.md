# Day 3 — File Upload, Path Traversal & SQL Injection (5 Solved Labs)

> Practice notes from **PortSwigger Web Security Academy** controlled labs. All testing techniques are strictly for **authorized, written-permission testing only**.

---

## Lab 1 — Unrestricted File Upload (RCE in Lab)
- **Official Name:** Unrestricted File Upload (`CWE-434` / OWASP `A04:2021`)
- **Saral Naam:** Photo ki jagah `.php` code file upload ho jaana aur server ka usse chala dena
- **Path Kahan Se Mila:** `Back to My Account` -> Burp `HTTP history` mein `<img src="/files/avatars/...">` apne aap dikhta hai!
- **Real Audit Rule:** Real apps par kabhi `.php` / web shell nahi — sirf harmless `.txt`/`.html`/invalid type checks.
- **4-Layer Fix:** (1) Extension allow-list (`.jpg`, `.png`), (2) magic bytes / real MIME verify, (3) UUID rename + non-executable storage (S3/CDN), (4) max size limit.

## Lab 2 — File Upload via Content-Type Restriction Bypass
- **Official Name:** MIME / Content-Type Spoofing (`CWE-434`)
- **Burp Steps:** `POST /my-account/avatar` -> `Send to Repeater` -> file part ke `Content-Type: application/octet-stream` ko `image/jpeg` badlo -> `Send` -> `200 OK`!
- **Fix:** Client-supplied `Content-Type` header par kabhi bharosa mat karo — server-side extension + magic bytes check lagao.

## Lab 3 — Path Traversal (Simple Case)
- **Official Name:** Path / Directory Traversal (`CWE-22` / OWASP `A01:2021`)
- **Burp Tip:** Top-right **`Filter on` toggle OFF** karo taaki `GET /image?filename=68.jpg` dikhe!
- **Burp Steps:** `Send to Repeater` -> `filename=../../../etc/passwd` -> `Send` -> `root:x:0:0:...` (Linux safe PoC; Windows: `C:\Windows\win.ini`).
- **Common Real Endpoints:** `/download?file=`, `/image?filename=`, `/view?doc=`, `/export?report=`
- **Fix:** Allow-list / DB file ID use karo + canonical real-path check (allowed directory ke bahar block).

## Lab 4 — SQL Injection (WHERE Clause — Hidden Data)
- **Official Name:** SQL Injection (`CWE-89` / OWASP `A03:2021` — Critical)
- **Burp Steps:** `GET /filter?category=Gifts` -> `Send to Repeater` -> `Gifts'+OR+1=1--` -> `Send` -> `200 OK` + hidden/unreleased products!
- **Fix:** **Parameterized Queries / Prepared Statements** (user input kabhi SQL string mein seedha concatenate mat karo).

## Lab 5 — SQL Injection (Login Bypass as Administrator)
- **Official Name:** SQL Injection Authentication Bypass (`CWE-89` / `A07:2021`)
- **Payload:** Username: `administrator'--` | Password: `abc` (kuch bhi) -> password check comment out -> Admin login!
- **Fix:** Parameterized Queries / Prepared Statements + bcrypt/argon2 password hashing.
