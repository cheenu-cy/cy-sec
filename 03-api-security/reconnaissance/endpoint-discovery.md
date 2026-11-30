# API Endpoint Discovery

**Track:** API Security  
**Primary reference:** [Official learning resource](https://portswigger.net/web-security/learning-paths/api-testing)

## Learn
1. REST resource and route patterns
2. Discover endpoints from browser traffic, application links and known API specifications
3. Crawl only in-scope application paths
4. Use a controlled wordlist to identify likely routes
5. Record methods, parameters, content types, status and authentication behavior
6. Deduplicate and normalize routes; distinguish observed evidence from guesses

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
