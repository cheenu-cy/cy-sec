# Mass Assignment

**Track:** API Security  
**Primary reference:** [Official learning resource](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)

## Learn
1. Automatic binding of request fields to application objects
2. Protected, derived and administrative fields
3. Unexpected writable properties
4. Allowlisted input DTOs and explicit field mapping
5. Server-side validation and authorization
6. Regression tests for protected fields

## Practice
- Use OWASP crAPI, PortSwigger API labs or your own local test API.
- Define the test account, role, object and expected behavior before testing.
- Capture the request and response in Burp Suite.
- Use automation only for repeatable checks after the manual behavior is understood.

## Evidence to collect
- Endpoint and method.
- Test identity and authorization context.
- Input or state transition tested.
- Expected and observed result.
- Root cause, impact, mitigation and retest evidence.

## Completion checklist
- [ ] Explain the vulnerability and its root cause.
- [ ] Complete one relevant authorized lab.
- [ ] Validate behavior with a second test case or role.
- [ ] Describe a defensive implementation.
- [ ] Add a report under `reports/lab-reports/`.

## Lab log
| Date | Lab / target | Result | Evidence / report |
|---|---|---|---|
| | | | |
