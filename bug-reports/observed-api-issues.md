# Observed API Issues

These are execution observations, not confirmed defects until reproduced and checked against the API contract.

## OBS-001 — Incomplete booking payload returns 500
- Request: POST `/booking`
- Payload contained only `firstname` and `lastname`.
- Observed: `500 Internal Server Error`.
- Expected: A controlled validation response would generally be preferable; confirm the API's documented behavior.
- Status: Needs reproduction and investigation.

## OBS-002 — Delete non-existent booking returns 403
- Request: DELETE `/booking/99999999`
- Cookie header was configured as `token={{token}}`.
- Observed: `403 Forbidden`.
- Status: Needs reproduction. Confirm token freshness, request headers, and API behavior before classifying as a defect.
