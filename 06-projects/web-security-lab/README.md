# Project — Web Security Lab

## Objective
Maintain a controlled vulnerable/secure application lab to understand vulnerability root causes and verify remediation. Use local Docker containers or official hosted training labs.

## Lab scope
- Authentication and session workflows.
- Role and object-level authorization with two or more test accounts.
- Injection examples in deliberately vulnerable code.
- File handling and server-side request behavior.
- Secure counterpart implementations for selected vulnerabilities.

## Suggested layout
- `vulnerable-app/`: deliberately vulnerable examples kept isolated.
- `secure-app/`: corrected implementations.
- `tests/`: regression and negative authorization tests.
- `reports/`: sanitized evidence and findings.

## Requirements
1. Keep the lab isolated from public networks where practical.
2. Use synthetic data and test credentials only.
3. Do not expose intentionally vulnerable services publicly.
4. Document the affected code path and root cause.
5. Apply a fix and create a regression test.

## Definition of done
At least three vulnerability classes demonstrated in a local lab, each with a vulnerable example, a secure implementation, a repeatable test and a short report.
