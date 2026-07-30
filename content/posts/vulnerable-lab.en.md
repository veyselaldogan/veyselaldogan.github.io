+++
date = '2026-07-29T13:00:00+03:00'
draft = false
title = 'Building a Deliberately Vulnerable Web App'
translationKey = 'vulnerable-lab'
tags = ['web security', 'owasp', 'sql injection', 'xss', 'nodejs']
+++
The fastest way to understand a vulnerability is to build one. So instead of only reading about the OWASP Top 10, I wrote a small web application that is insecure on purpose — in the spirit of DVWA and OWASP Juice Shop, but built from scratch so I could see exactly where each flaw lives.

Every vulnerability in the project is implemented, exploited with a working payload, and documented with its root cause, its fix, and its OWASP category. This write-up walks through the first two: **SQL injection** and **cross-site scripting (XSS)**.

> Source code, per-vulnerability docs, and setup: [github.com/veyselaldogan/vulnerable-lab](https://github.com/veyselaldogan/vulnerable-lab)

## The stack

I kept it deliberately small — Node.js with Express, the built-in `node:sqlite` module for storage, and EJS for templating. A minimal stack matters here: the less framework noise there is, the more clearly the vulnerable line of code stands out.

## Finding 01 — SQL Injection: logging in without a password

**OWASP A03 · Injection · POST /login**

The login handler builds its database query by pasting the username straight into the SQL string. That single shortcut is the whole vulnerability:

```js
// user input dropped directly into the query text
SELECT * FROM users
WHERE username = '${username}' AND password = '${password}'
```

Because the input is part of the command rather than treated as data, I can rewrite the query's logic from the login form. Typing `admin' --` into the username field turns the query into this:

```sql
SELECT * FROM users
WHERE username = 'admin' --' AND password = ''
```

My single quote closes the `username` string early, and `--` starts a SQL comment that deletes the rest of the line — including the entire password check. The query now simply asks for the `admin` row, and I'm logged in as an administrator without ever knowing the password.

**Fix:** Use parameterized queries (`?` placeholders). The input is then bound as a value and can never change the query's structure — quotes and dashes stay harmless text.

## Finding 02 — Cross-Site Scripting: running my code in your browser

**OWASP A03 · Injection · GET /search, /guestbook**

EJS has two ways to print a value: `<%= %>` escapes HTML (safe), and `<%- %>` prints it raw (dangerous). I used the raw tag on purpose in two places, and each one produces a different flavor of XSS.

In the search box, the query is echoed straight back into the page. This payload:

```html
<img src=x onerror=alert('XSS')>
```

isn't shown as text — the browser reads it as a real element. The image fails to load, the `onerror` handler fires, and my JavaScript runs. That's **reflected XSS**: the attack has to reach each victim through a crafted link.

The guestbook is worse. Comments are saved to the database and rendered raw, so a payload left once runs in the browser of every visitor, with no link required. That's **stored XSS** — persistent and self-spreading.

One practical lesson came out of testing it. The `alert()` box stopped appearing after a few comments, which looked like the attack had failed. It hadn't — browsers suppress repeated dialogs. Swapping in a payload that repaints the page background proved the code was still executing:

```html
<img src=x onerror="document.body.style.background='red'">
```

Real payloads are silent anyway — stealing a session cookie leaves no popup. So a visible side effect, or the browser console, is the honest way to verify. **Confirm; don't assume.**

**Fix:** Escape on output (`<%= %>`), sanitize any HTML that genuinely must be allowed, and add a Content-Security-Policy as a second layer.

## What I took away

- Both flaws share one root cause: input that should be data gets treated as code. Recognizing that pattern is most of the battle.
- The fix is almost always about boundaries — parameterized queries and output encoding keep user input on the data side of the line.
- Documenting each finding against the OWASP Top 10, with its exploit and its fix, turned a pile of broken code into something I can actually explain.
- Verify results directly. A missing alert box is not proof of safety.

---

*Note: The application described here is intentionally insecure and exists for education only. It is meant to run on localhost or an isolated lab — never deployed to a public server.*
