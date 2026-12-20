# API Test Cases

| ID | Scenario | Method | Endpoint | Expected result | Observed result |
|---|---|---|---|---|---|
| TC-01 | Health check | GET | `/ping` | Successful health response | Executed; detailed status not supplied |
| TC-02 | Generate authentication token with valid credentials | POST | `/auth` | 200 OK and token | Token returned |
| TC-03 | Create booking with valid data | POST | `/booking` | 200 OK and booking ID | 201 Created reported by tester |
| TC-04 | Get booking by valid ID | GET | `/booking/{bookingId}` | 200 OK and booking details | Executed; details returned |
| TC-05 | Update existing booking | PUT | `/booking/{bookingId}` | 200 OK and updated details | 200 OK after refreshing token |
| TC-06 | Partially update booking | PATCH | `/booking/{bookingId}` | 200 OK and changed fields | 403 Forbidden observed |
| TC-07 | Delete existing booking | DELETE | `/booking/{bookingId}` | 201 Created | Executed; detailed result not supplied |
| TC-08 | Get non-existent booking | GET | `/booking/99999999` | 404 Not Found | 404 Not Found |
| TC-09 | Invalid login credentials | POST | `/auth` | 200 OK with Bad credentials response | 200 OK / Bad credentials |
| TC-10 | Create booking with missing fields | POST | `/booking` | Validation error (to be confirmed) | 500 Internal Server Error |
| TC-11 | Delete non-existent booking | DELETE | `/booking/99999999` | 405/404 behavior to be verified against API contract | 403 Forbidden observed |

> Results reflect the responses reported during manual execution. Re-run cases before presenting this as a final regression report.
