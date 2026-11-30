# OAuth 2.0 for APIs

**Track:** API Security  
**Primary reference:** [Official learning resource](https://portswigger.net/web-security/oauth)

## Learn
1. OAuth roles and authorization code flow
2. PKCE and exact redirect URI validation
3. State parameter and CSRF protection
4. Scopes and least privilege
5. Access token versus refresh token
6. Resource-server token validation and audience checks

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
