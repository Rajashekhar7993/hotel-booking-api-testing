# Test Execution Summary

## Project

Hotel Booking API Testing

## Execution approach

A Postman collection with JavaScript assertions, executed using Newman against the public RESTful Booker demo API.

## Latest committed Newman report

The committed HTML report records this execution:

| Metric | Result |
|---|---:|
| Requests executed | 12 |
| Assertions | 20 |
| Failed assertions | 0 |

See the [Newman HTML report](newman-report.html) for the detailed output.

## Coverage

The collection includes health check, authentication, booking creation, retrieval, full update, partial update, deletion, and negative request scenarios. It chains the authentication token and booking ID between requests.

## Observed API behaviour

The separate [observed API issues and behaviour](../bug-reports/observed-api-issues.md) document records responses seen during exploratory negative testing. These observations are distinct from the automated Newman pass/fail result; an unexpected API response does not automatically mean a collection assertion failed.

## Notes

- The API is a public demo service. Its availability and data may change.
- Do not commit personal tokens or secrets.
