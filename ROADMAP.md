# Roadmap — Phase 02 and Phase 03

**Scope:** Web Application Security followed by API Security.  
**Suggested pace:** 12 weeks, approximately 8–10 focused hours per week. Adjust the duration when a topic needs more practice; do not move on just to satisfy a calendar.

## Phase 02 — Web Application Security (Weeks 1–7)

| Week | Focus | Required coverage | Main learning source |
|---|---|---|---|
| 1 | Authentication and sessions | Password security, enumeration, reset flows, MFA, sessions, cookies, JWT, OAuth | [PortSwigger Authentication](https://portswigger.net/web-security/authentication) |
| 2 | Access control and business logic | RBAC/ABAC, IDOR, horizontal/vertical escalation, forced browsing, workflow and race-condition flaws | [Access control](https://portswigger.net/web-security/access-control) · [Business logic](https://portswigger.net/web-security/logic-flaws) |
| 3 | Injection | SQLi, blind SQLi, UNION/error-based concepts, NoSQL injection, safe query construction | [SQLi](https://portswigger.net/web-security/sql-injection) · [NoSQLi](https://portswigger.net/web-security/nosql-injection) |
| 4 | XSS and client-side security | Reflected, stored and DOM XSS; CSRF, CORS, clickjacking, WebSockets | [XSS](https://portswigger.net/web-security/cross-site-scripting) |
| 5 | SSRF and server-side flaws | SSRF, blind SSRF, path traversal, command injection, SSTI | [SSRF](https://portswigger.net/web-security/ssrf) |
| 6 | File and parser vulnerabilities | File upload, XXE, insecure deserialization | [File upload](https://portswigger.net/web-security/file-upload) · [XXE](https://portswigger.net/web-security/xxe) |
| 7 | Advanced web vulnerabilities | Request smuggling, host-header attacks, cache issues, prototype pollution, information disclosure | [PortSwigger labs](https://portswigger.net/web-security/all-labs) |

### Phase 02 completion criteria

- Explain the root cause and impact of each core vulnerability.
- Complete relevant Apprentice labs independently and selected Practitioner labs.
- Reproduce findings in a controlled lab using Burp Suite.
- Explain a realistic remediation and verify it where source code is available.
- Produce at least five clear lab reports across different vulnerability classes.

## Phase 03 — API Security (Weeks 8–12)

| Week | Focus | Required coverage | Main learning source |
|---|---|---|---|
| 8 | API fundamentals and reconnaissance | REST, HTTP semantics, JSON, OpenAPI, endpoint discovery, JavaScript references, inventory | [PortSwigger API testing](https://portswigger.net/web-security/learning-paths/api-testing) |
| 9 | API authentication and authorization | API keys, bearer tokens, JWT, OAuth, BOLA, BFLA, BOPLA, mass assignment | [OWASP API Security](https://owasp.org/www-project-api-security/) |
| 10 | API risk categories | Resource consumption, sensitive business flows, SSRF, misconfiguration, unsafe API consumption | [OWASP API Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) |
| 11 | Inventory and advanced APIs | Shadow/zombie APIs, injection, GraphQL, WebSockets | [GraphQL testing](https://portswigger.net/web-security/graphql) |
| 12 | Assessment methodology | Scoping, discovery, authentication, authorization, validation, reporting and retesting | [crAPI](https://owasp.org/www-project-crAPI/) |

### Phase 03 completion criteria

- Build an inventory of endpoints from an authorized test application.
- Explain and test object-, function- and property-level authorization.
- Assess an API against the OWASP API Security Top 10 (2023).
- Test a local crAPI instance and document reproducible findings.
- Produce a complete API assessment report with evidence and remediation.

## Lab progression

1. Read the topic overview.
2. Complete introductory labs before advanced labs.
3. Reproduce the behavior manually in Burp Repeater.
4. Explain why the issue occurs.
5. Record request/response evidence (redact tokens and sensitive values).
6. Describe remediation and verification.
7. Add a tracker task only when the task has a clear completion condition.

## Practice targets

Use PortSwigger Academy, OWASP Juice Shop, OWASP crAPI and applications you create locally. Do not test public systems without explicit authorization.

## Next phase

After completing Phases 02 and 03, continue to AI Foundations: LLM architecture, model APIs, embeddings, RAG and agent tool-calling. The API and access-control knowledge here will be directly relevant to AI application security.
