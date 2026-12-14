---
title: SQL Injection
description: What is SQL Injection?
author: exekit
github: https://github.com/exekit-org/wiki./blob/main/Penetration%20Testing/Web/SQL%20Injection/index.md
tags:
  - SQL-Injection
  - Web
---

As security testers, we need at least a solid foundational understanding of how SQL injections work and what impact their exploitation can have.

## What Is SQL Injection (SQLi)?

**SQL Injection (SQLi)** is a security vulnerability that allows an attacker to interfere with the structure of the SQL queries an application sends to its database.

The widespread adoption of dynamic web applications and APIs backed by relational database management systems (RDBMS), combined with unsafe query construction, has made SQLi one of the best-known and most dangerous web security flaws. Importantly, SQL injection vulnerabilities are **not caused by a flaw in the DBMS itself**, but by a mistake on the application side: the application mixes query code with untrusted user input (for example, through direct string concatenation instead of parameterized queries), while the database simply executes the resulting syntactically valid query as intended.

Consider an application that builds an authentication query by directly interpolating user input:

```sql
SELECT * FROM users WHERE username = '$username' AND password = '$password';
```

If an attacker supplies `admin'-- ` in the `$username` field, the resulting query changes its logic:

```sql
SELECT * FROM users WHERE username = 'admin'-- ' AND password = '...';
```

The single quote closes the string literal, and `-- ` comments out the remainder of the query along with the password check — as a result, the application may authenticate the attacker as `admin`.

## Why Is SQLi Dangerous?

Successful exploitation of a SQL injection vulnerability lets an attacker manipulate internal application logic and reach far beyond reading a single table:

- **Exposure of sensitive data.** An attacker can extract data from tables they should not have access to, including user accounts, password hashes, personally identifiable information (PII), session tokens, and payment or business records.
- **Authentication and authorization bypass.** Altering query logic makes it possible to log in to accounts (including administrative ones) without knowing the password, or to escalate privileges within the application.
- **Compromise of data integrity and availability.** Depending on the query context and database user permissions, an attacker can modify existing records (for example, tampering with roles, balances, or prices), insert new data, or delete records and entire tables (`UPDATE`, `INSERT`, `DELETE`, `DROP`).
- **Escaping the DBMS and compromising infrastructure.** When the database account runs with excessive privileges, SQLi can lead to reading and writing local files on the server (for example, `LOAD_FILE()`, `INTO OUTFILE`), executing operating system commands (`xp_cmdshell` in Microsoft SQL Server, `COPY ... FROM PROGRAM` in PostgreSQL), or issuing network requests from the database server to internal services (SSRF and pivoting deeper into the internal network).

## Main Types of SQL Injection

Based on how query results are retrieved, SQL injections are commonly divided into three main categories:

### Classic (In-Band SQLi)

The attacker uses the same communication channel both to deliver the payload and to receive the results directly in the application's response. In-band SQLi splits into two primary techniques:

- **Union-based** — used when the results of the original query are rendered in the page. By matching the column count and compatible data types, we can combine the output of the legitimate query with our own `SELECT` statement using the `UNION` operator and display the extracted data in the user interface.
- **Error-based** — used when the server returns verbose DBMS or backend error messages in its response. By deliberately triggering a database evaluation error, we can force the DBMS to include the extracted data directly inside the error text.

### Blind (Inferential SQLi)

In more complex scenarios, the application neither returns query results nor exposes database errors, forcing us to work blind and reconstruct data indirectly:

- **Boolean-based** — conditional expressions are injected into the query, and we observe any detectable difference in the application's response depending on whether the condition evaluates to `TRUE` or `FALSE` (such as changes in page content, HTTP status code, redirect behavior, or response size).
- **Time-based** — used when the application's response remains identical regardless of whether the condition is true or false. We inject a conditional expression that triggers a time delay when `TRUE` (for example, using `SLEEP()`, `pg_sleep()`, or `WAITFOR DELAY`) and infer the result from the server's response time.

### Out-of-Band (OOB SQLi)

Used when retrieving results directly or via time delays is either impossible or impractical (for example, when the vulnerable query is processed asynchronously). In this case, the DBMS is instructed to exfiltrate the extracted data over an external network channel — typically via a DNS or HTTP request to a server controlled by the tester.

---

## References

- [PortSwigger Web Security Academy — SQL injection](https://portswigger.net/web-security/sql-injection)
- [SQL Injection Knowledge Base (sqlinjection.net)](https://www.sqlinjection.net/)
