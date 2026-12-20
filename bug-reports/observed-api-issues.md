# Observed API Issues

Found while testing RESTful Booker on 20 Dec 2026 using the Newman run in `reports/newman-report.html`.

## BUG-001: Missing fields cause a server error

| Field | Detail |
|---|---|
| Severity | Medium |
| Request | `POST /booking` |
| Test | Create Booking - Missing Fields |
| Body | `{"firstname": "Raj", "lastname": "Tester"}` |
| Expected | 400 Bad Request with a validation message |
| Actual | **500 Internal Server Error** |
| Why it matters | Invalid client input should be rejected with a 4xx. A 500 suggests the server fails on unvalidated input. |

## BUG-002: Deleting a non-existent booking returns 405

| Field | Detail |
|---|---|
| Severity | Low |
| Request | `DELETE /booking/99999999` |
| Test | Delete Invalid Booking |
| Expected | 404 Not Found |
| Actual | **405 Method Not Allowed** |
| Why it matters | DELETE is supported on this resource, so 405 is misleading. `GET` on the same ID correctly returns 404. |

## BUG-003: Wrong credentials return 200

| Field | Detail |
|---|---|
| Severity | Low |
| Request | `POST /auth` |
| Test | Invalid Authentication |
| Body | `{"username": "admin", "password": "wrongpassword"}` |
| Expected | 401 Unauthorized |
| Actual | **200 OK** with `{"reason": "Bad credentials"}` and no token |
| Why it matters | Clients checking only the status code could treat a failed login as success. |

## Observation: Health check returns 201

`GET /ping` returns **201 Created** instead of 200. This matches the API documentation, so it is recorded as an unusual but documented behaviour, not a defect.

## Not treated as a defect

During manual testing, a `PATCH` response showed `totalprice: 111`, which did not match the earlier `PUT` value. The API is a shared public sandbox that resets and is used by other testers, so this was not reproducible in the automated run and is not reported as a bug.
