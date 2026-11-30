# Injection Vulnerabilities

Injection occurs when untrusted input changes the meaning of a command, query or interpreted expression.

## Order
1. SQL query structure and parameterized queries.
2. In-band SQL injection: error-based and UNION-based concepts.
3. Blind SQL injection: boolean and time-based inference.
4. NoSQL query structure and operator injection.
5. Reflected, stored and DOM-based XSS.
6. OS command injection and safe process execution.
7. Server-side template injection and safe rendering.

## Resources
- [SQL Injection](https://portswigger.net/web-security/sql-injection)
- [NoSQL Injection](https://portswigger.net/web-security/nosql-injection)
- [XSS](https://portswigger.net/web-security/cross-site-scripting)
- [OS Command Injection](https://portswigger.net/web-security/os-command-injection)
- [SSTI](https://portswigger.net/web-security/server-side-template-injection)

For each issue, explain the interpreter boundary and the coding pattern that prevents untrusted input from becoming executable syntax.
