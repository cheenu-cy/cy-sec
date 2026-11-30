# API Reconnaissance

**Goal:** Build an evidence-backed inventory of an API's exposed routes, methods, parameters, schemas and authentication requirements.

## Order
1. REST and HTTP request/response anatomy.
2. Browser traffic and Burp site map.
3. OpenAPI/Swagger discovery and parsing.
4. JavaScript endpoint and route extraction.
5. Crawling and wordlist-assisted discovery.
6. HTTP method and content-type identification.
7. Parameter and schema discovery.
8. API version, shadow API and deprecated endpoint inventory.

## Resources
- [PortSwigger API Testing](https://portswigger.net/web-security/learning-paths/api-testing)
- [OpenAPI Specification](https://swagger.io/specification/)
- [OWASP API9 — Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/)

## Deliverable
An endpoint inventory containing method, path, source of discovery, observed status, content type, authentication requirement and confidence. A 200 response alone does not prove an endpoint is valid or useful.
