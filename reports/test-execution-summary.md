# Test Execution Summary

## Project
Hotel Booking API Testing

## Execution approach
Manual request execution in Postman against the Restful Booker demo API.

## Summary of reported observations
- Valid booking creation: 201 Created reported.
- Valid booking update: 200 OK reported.
- Non-existent booking retrieval: 404 Not Found.
- Invalid authentication: 200 OK with a Bad credentials response.
- Incomplete booking creation: 500 Internal Server Error.
- Delete non-existent booking: 403 Forbidden.

## Notes
A complete pass/fail count is intentionally not stated because the full collection run results and all assertions have not yet been exported. The 500 and 403 responses are tracked as unexpected observations requiring investigation.

## Evidence still to add
- Exported Postman collection JSON
- Postman environment export with secrets removed
- Collection Runner results
- Screenshots of key requests and responses
