# WebSocket API Security

**Track:** API Security  
**Reference:** [PortSwigger WebSockets](https://portswigger.net/web-security/websockets)

## Learn
1. HTTP Upgrade handshake and connection lifecycle.
2. Origin validation and cross-site WebSocket hijacking.
3. Authentication during connection setup.
4. Authorization for each message/action.
5. Message schema validation and untrusted payload handling.
6. Connection limits, message rate limits and resource management.
7. Logging, session expiry and secure connection termination.

## Practice
Use Burp Suite and an application you own or an Academy lab. Compare allowed and denied messages across test accounts. Verify that authorization is enforced server-side for each sensitive action.

## Completion checklist
- [ ] Explain the handshake and Origin header.
- [ ] Identify authentication and authorization boundaries.
- [ ] Complete a relevant lab independently.
- [ ] Document a secure message-handling design.
