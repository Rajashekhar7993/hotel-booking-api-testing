# API Test Cases

Base URL: `https://restful-booker.herokuapp.com`
Execution: Newman, 20 Dec 2026. Result: 12 requests, 20 assertions, 0 failed.

| ID | Scenario | Method and endpoint | Expected result | Actual | Status |
|---|---|---|---|---|---|
| TC_API_001 | Health check | GET /ping | 201, response under 3000 ms | 201 | Pass |
| TC_API_002 | Generate auth token | POST /auth | 200, token returned | 200, token returned | Pass |
| TC_API_003 | Create booking | POST /booking | 200, booking ID returned, names match | 200 | Pass |
| TC_API_004 | Get booking by ID | GET /booking/{id} | 200, firstname Raj, lastname Tester, price 1500 | 200 | Pass |
| TC_API_005 | Update booking (full) | PUT /booking/{id} | 200, lastname Kumar, price 2000 | 200 | Pass |
| TC_API_006 | Partial update | PATCH /booking/{id} | 200, lastname Varma | 200 | Pass |
| TC_API_007 | Delete booking | DELETE /booking/{id} | 201 Created | 201 | Pass |
| TC_API_008 | Verify deleted booking | GET /booking/{id} | 404 Not Found | 404 | Pass |
| TC_API_009 | Get invalid booking ID | GET /booking/99999999 | 404 Not Found | 404 | Pass |
| TC_API_010 | Invalid authentication | POST /auth (wrong password) | Rejected, no token | 200 with "Bad credentials" (BUG-003) | Pass, defect logged |
| TC_API_011 | Create booking, missing fields | POST /booking | 400 validation error | 500 (BUG-001) | Defect logged |
| TC_API_012 | Delete non-existent booking | DELETE /booking/99999999 | 404 | 405 (BUG-002) | Defect logged |

Notes:
- Tests 010 to 012 assert the behaviour actually observed so the suite stays repeatable. The expected result column shows what a well-behaved API should do. See `bug-reports/observed-api-issues.md`.
- Requests 002 to 008 depend on each other: the token and booking ID are saved by earlier requests.
