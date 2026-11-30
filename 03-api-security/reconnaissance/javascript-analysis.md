# JavaScript Endpoint Analysis

**Track:** API Security  
**Primary reference:** [Official learning resource](https://portswigger.net/web-security/learning-paths/api-testing)

## Learn
1. Frontend bundles and source maps
2. Find route strings, API base URLs and version patterns
3. Identify HTTP client usage and request construction
4. Trace parameters and headers from frontend code
5. Recognize exposed configuration versus actual secrets
6. Validate every discovered route against the running application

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
