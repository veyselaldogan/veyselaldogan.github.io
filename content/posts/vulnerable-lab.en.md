+++
date = '2026-07-29T13:00:00+03:00'
draft = false
title = 'Building a Deliberately Vulnerable Web App'
translationKey = 'vulnerable-lab'
tags = ['web security', 'owasp', 'sql injection', 'xss', 'idor', 'nodejs']
+++
The fastest way to understand a vulnerability is to build one. So instead of only reading about the OWASP Top 10, I built a small web application that is insecure on purpose — a little store called "ShopLab" with a real session-based login. In the spirit of DVWA and OWASP Juice Shop, but from scratch so I could see exactly where each flaw lives.

Every vulnerability is exploited with a working payload and documented with its root cause, its fix, and its OWASP category. This write-up covers three classes: **SQL injection**, **cross-site scripting (XSS)**, and **broken access control (IDOR)**.

> Source code, per-vulnerability docs, and setup: [github.com/veyselaldogan/vulnerable-lab](https://github.com/veyselaldogan/vulnerable-lab)

## The stack

Node.js with Express, `express-session` for the login, the built-in `node:sqlite` module for storage, and EJS for templating. A minimal stack matters: the less framework noise there is, the more clearly the vulnerable line stands out.

## Finding 01 — SQL Injection

**OWASP A03 · Injection**

Both vulnerable queries share one mistake: user input is pasted straight into the SQL string, so it is treated as command rather than data. The same flaw enables two different attacks.

**Authentication bypass.** Typing `admin' --` into the login form turns the query into:

```sql
SELECT * FROM users WHERE username = 'admin' --' AND password = ''
```

The quote closes the string early and `--` comments out the password check. I log in as admin without a password.

**Data exfiltration (UNION).** The product search returns many rows, which lets me append data from another table with `UNION SELECT`:

```
' UNION SELECT username, password, role FROM users -- 
```

Because `UNION` merges two result sets with the same column count, every user's credentials appear in the product list. One flaw, escalating from unlocking the door to emptying the vault.

**Fix:** Parameterized queries (`?` placeholders). Input is bound as a value, so quotes, `--`, and `UNION` stay harmless text.

## Finding 02 — Cross-Site Scripting (XSS)

**OWASP A03 · Injection**

EJS prints values two ways: `<%= %>` escapes HTML (safe), `<%- %>` prints it raw (dangerous). I used the raw tag on purpose, producing two flavors of XSS.

```html
<img src=x onerror=alert('XSS')>
```

In the search box this is **reflected** — the browser reads it as a real element, the image fails, `onerror` fires, my JavaScript runs. In the guestbook it is **stored**: the comment is saved and rendered raw, so it runs in the browser of every visitor with no link required — persistent and more dangerous.

A lesson from testing: `alert()` gets suppressed after a few fires and looks like failure. A visible side effect proves execution: `<img src=x onerror="document.body.style.background='red'">`. Confirm; don't assume.

**Fix:** Escape on output (`<%= %>`), sanitize any HTML that must be allowed, add a Content-Security-Policy.

## Finding 03 — Broken Access Control (IDOR)

**OWASP A01 · Broken Access Control**

The store makes you log in, and the account page shows only your own orders. That is what makes these two flaws realistic: authentication is present, but authorization — the check that you may touch a specific object — is missing.

**Reading another user's data.** Each order opens at `/order?id=2`. The server fetches the order by id and never checks it belongs to me. Changing the id to `1` reveals another customer's order — name, phone, delivery address, masked card. Incrementing the id walks the whole customer table.

**Account takeover (write).** The change-password form carries the target user's id in a hidden field. The server updates whichever `user_id` it receives, without comparing it to the session. Editing that field from `2` to `1` and submitting a new password changes the admin's password — and I log in as admin. Reading escalates to full takeover.

Both queries here are parameterized — this is not SQL injection. The input is valid and safely handled; the flaw is the missing ownership check. That is what makes IDOR a different class: an authorization failure, not an input-handling one.

**Fix:** Derive identity from the session, never from a client-supplied id or hidden field; add ownership/role checks; prefer unguessable references (UUIDs) over sequential ids.

## What I took away

- Injection flaws share one root cause: input that should be data is treated as code.
- Access-control flaws share a different one: trusting a client-supplied reference. The fix is to decide identity and permission on the server, from the session.
- Documenting each finding against the OWASP Top 10, with its exploit and its fix, turned a pile of broken code into something I can actually explain.
- Verify results directly. A missing alert box is not proof of safety.

---

*Note: The application described here is intentionally insecure and exists for education only. It is meant to run on localhost or an isolated lab — never deployed to a public server.*
