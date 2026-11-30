# API Security Assessment

**Track:** API Security  
**References:** [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) · [PortSwigger API Testing](https://portswigger.net/web-security/learning-paths/api-testing)

## Assessment sequence
1. **Scope:** confirm written authorization, allowed hosts, test accounts, rate limits and prohibited actions.
2. **Reconnaissance:** collect documentation, routes, methods, parameters and API versions.
3. **Inventory:** record source, owner (if known), authentication, data type and confidence for each endpoint.
4. **Authentication:** inspect API keys, bearer tokens, JWT/OAuth flows, expiry and revocation.
5. **Authorization:** test BOLA, BFLA, BOPLA, role boundaries and tenant isolation.
6. **Input handling:** test schema validation, SQL/NoSQL injection and unsafe processing.
7. **Business/resource risks:** review sensitive workflows, quotas, pagination, upload size and expensive actions.
8. **Configuration/integrations:** inspect CORS, error handling, debug exposure and third-party response validation.
9. **Evidence:** preserve sanitized requests, responses, test identities and reproduction steps.
10. **Report:** describe root cause, impact, severity, remediation and references.
11. **Retest:** verify the fix and check for regressions.

## Deliverables
- Endpoint inventory.
- Authentication and role matrix.
- Test matrix mapped to OWASP API Top 10.
- Finding reports with sanitized evidence.
- Executive summary and remediation priorities.
- Retest record.

## Rules
Only assess systems you own or have explicit authorization to test. Avoid destructive tests and production data access unless the scope explicitly permits them.
