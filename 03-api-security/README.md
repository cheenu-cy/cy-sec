# 03 — API Security

**Goal:** Discover API attack surfaces, understand authentication and authorization, test API-specific risks and produce a structured assessment report.

## Learning order
1. [Reconnaissance](reconnaissance/README.md)
2. [Authentication](authentication/README.md)
3. [Authorization](authorization/README.md)
4. [Vulnerability testing](vulnerability-testing/README.md)
5. [Advanced APIs](advanced/README.md)

## Primary resources
- [PortSwigger API Testing](https://portswigger.net/web-security/learning-paths/api-testing)
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP crAPI](https://owasp.org/www-project-crAPI/)

## Testing order
Scope → documentation discovery → endpoint inventory → authentication mapping → object/function/property authorization → input validation → resource and business-flow tests → configuration and integration review → reporting → retest.

## Practice requirements
Use crAPI, Juice Shop, PortSwigger labs and APIs you own or are explicitly authorized to test. Use at least two test accounts to check object ownership and role boundaries.

## Exit criteria
Create an endpoint inventory, explain and test BOLA/BFLA/BOPLA, assess an API against the OWASP API Top 10 and write a reproducible assessment report.
