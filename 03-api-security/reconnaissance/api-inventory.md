# API Inventory Management

**Track:** API Security  
**Primary reference:** [Official learning resource](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/)

## Learn
1. API asset and endpoint inventories
2. Versioning and lifecycle management
3. Shadow, zombie and deprecated APIs
4. Development, staging and production differences
5. Documentation drift and missing ownership
6. Inventory fields: method, route, version, auth, owner, status and source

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
