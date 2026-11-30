# Broken Object Level Authorization (BOLA)

**Track:** API Security  
**Primary reference:** [Official learning resource](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)

## Learn
1. Object identifiers in paths, queries and request bodies
2. Ownership and tenant relationships
3. Authorization check on every object access
4. Horizontal access-control testing with two accounts
5. Read and write operations on owned versus unowned objects
6. Server-side enforcement and regression tests

## Practice
- Use PortSwigger API testing labs, OWASP crAPI or an API you own.
- Capture real requests in Burp Proxy and inspect them in Repeater.
- Use Python HTTPX/Requests for repeatable tests only after understanding the manual request.
- Keep a record of the source and confidence for each observation.

## Evidence to collect
- Endpoint, method and relevant parameter/schema.
- Authentication state and test-user role.
- Request/response evidence with tokens and personal data redacted.
- Expected behavior versus observed behavior.
- Root cause, impact, remediation and retest result.

## Completion checklist
- [ ] Explain the topic and its security boundary.
- [ ] Complete at least one relevant authorized lab.
- [ ] Reproduce a result independently.
- [ ] Document prevention or secure implementation.
- [ ] Add evidence to `reports/lab-reports/`.

## Lab log
| Date | Lab / target | Result | Evidence / report |
|---|---|---|---|
| | | | |
