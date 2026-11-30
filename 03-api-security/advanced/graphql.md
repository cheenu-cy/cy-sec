# GraphQL Security

**Track:** API Security  
**Reference:** [PortSwigger GraphQL API vulnerabilities](https://portswigger.net/web-security/graphql)

## Learn
1. GraphQL schema, types, fields and arguments.
2. Queries versus mutations.
3. Introspection and schema discovery.
4. Nested queries and resolver behavior.
5. Authentication and authorization at resolver/object level.
6. Excessive data exposure and field-level access.
7. Query depth, complexity and resource consumption.
8. Error messages and information disclosure.
9. Batching and rate-limiting considerations.

## Practice
Use PortSwigger GraphQL labs or a local GraphQL API. Check authorization at resolver boundaries, not only at the endpoint. Compare user roles and test query limits.

## Completion checklist
- [ ] Explain query and mutation behavior.
- [ ] Inspect a schema in an authorized lab.
- [ ] Test object and field authorization.
- [ ] Explain query-cost controls and safe error handling.
