# API Authorization

Authentication does not prove that a user is allowed to access every API resource or operation.

## Learn in order
1. Object-level authorization — BOLA.
2. Function-level authorization — BFLA.
3. Object property-level authorization — BOPLA.
4. Mass assignment and writable-field controls.
5. Horizontal and vertical privilege escalation.
6. Multi-tenant isolation and ownership checks.
7. Negative authorization tests.

## Resources
- [OWASP API1 — BOLA](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [OWASP API3 — BOPLA](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- [OWASP API5 — BFLA](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/)

## Required lab setup
Create two users and at least two roles in a local lab. Verify that user A cannot read or modify user B resources and that ordinary users cannot invoke privileged functions.
