# Wiki: /Engineering/Policies/PII-Handling-Standard

## Policy Scope
This standard applies to all customer-facing and attendee-facing APIs across SpaceRockIT.

## Mandatory Redaction Rules
1. **Email Redaction:** Any string field containing user-generated input must be passed through regex pattern matching (`[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}`) and replaced with `[redacted-email]` before logging or serializing into external responses.
2. **Synthetic Test Data Obligation:** Automated test suites must NEVER use real personal emails or phone numbers. All unit and integration test fixtures must use synthetic addresses (e.g. `alex.dev@enterprise.org`, `test.user@example.com`).