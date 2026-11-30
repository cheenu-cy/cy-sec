# Broken Function Level Authorization (BFLA)

**Track:** API Security  
**Primary reference:** [Official learning resource](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/)

## Learn
1. Function-level permissions and role matrices
2. Administrative and privileged operations
3. Authorization checks on every route and HTTP method
4. Horizontal versus vertical function access
5. Negative tests for each role and operation
6. Centralized server-side policy enforcement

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
