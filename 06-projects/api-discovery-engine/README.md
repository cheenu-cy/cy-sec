# Project — API Discovery Engine

## Objective
Build a Python tool that discovers and inventories endpoints from an explicitly authorized web application or local lab. The tool should distinguish confirmed observations from guesses and avoid treating HTTP 200 as proof that a route is a valid API endpoint.

## Suggested modules
- **Input/scope:** target allowlist, base URL validation and request limits.
- **OpenAPI parser:** read provided or authorized Swagger/OpenAPI documents.
- **JavaScript extraction:** extract candidate routes and API base paths from in-scope assets.
- **Crawler:** collect links and observed API calls from an authorized application.
- **Wordlist discovery:** optional, rate-limited route checks against an in-scope target.
- **Normalizer:** normalize paths and remove duplicates.
- **Verifier:** record method, status, content type, response signature and authentication behavior.
- **Reporter:** export JSON and HTML endpoint inventories.

## Minimum milestones
1. Accept a base URL and validate scope.
2. Parse a supplied OpenAPI file.
3. Extract candidate routes from local JavaScript fixtures.
4. Crawl a local lab and collect observed endpoints.
5. Normalize and deduplicate results.
6. Add timeouts, retries, concurrency limits and rate limiting.
7. Export a structured report with source and confidence.
8. Add unit tests and document false-positive limitations.

## Suggested stack
Python, HTTPX or Requests, argparse, JSON, pytest and optional HTML templates.

## Definition of done
A reproducible tool that inventories endpoints from a local lab, identifies each discovery source, handles failures cleanly and produces a useful report. Test only on authorized targets.

## Build log
| Milestone | Status | Evidence / commit |
|---|---|---|
| Scope and client | Not started | |
| OpenAPI parsing | Not started | |
| JavaScript extraction | Not started | |
| Crawl and normalize | Not started | |
| Verification and reporting | Not started | |
| Tests and documentation | Not started | |
