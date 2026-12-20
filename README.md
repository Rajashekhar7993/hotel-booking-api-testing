# Hotel Booking API Testing

API test suite for the public [RESTful Booker](https://restful-booker.herokuapp.com) hotel booking API, built with **Postman** (JavaScript assertions) and run from the command line with **Newman**.

## Results (latest run)

| Metric | Result |
|---|---|
| Requests executed | 12 |
| Assertions | 20 |
| Failed | 0 |

![Newman report](screenshots/newman-report.png)

Full HTML report: [`reports/newman-report.html`](reports/newman-report.html)

## What is tested

| Area | Coverage |
|---|---|
| Health check | `GET /ping` status and response time |
| Authentication | `POST /auth` token generation, token saved for later requests |
| Create | `POST /booking`, booking ID saved automatically |
| Read | `GET /booking/{id}` field-level checks |
| Update | `PUT /booking/{id}` full update |
| Partial update | `PATCH /booking/{id}` |
| Delete | `DELETE /booking/{id}` then `GET` returns 404 |
| Negative tests | Invalid ID, wrong credentials, missing fields, delete of non-existent ID |

Requests are chained: the token and booking ID are captured in one request and reused in the next. Every run creates its own booking, so it does not depend on existing data.

## Project structure

```
collections/   Postman collection (v2.1 JSON)
environments/  Environment template (no real tokens)
test-cases/    Test case document
bug-reports/   Defects and observations found during testing
reports/       Newman HTML report
screenshots/   Execution evidence
```

## How to run

Requires Node.js.

```bash
npx -y newman run collections/Hotel_Booking_API_Collection.json
```

Generate the HTML report:

```bash
npx -y -p newman -p newman-reporter-htmlextra newman run collections/Hotel_Booking_API_Collection.json \
  -r cli,htmlextra --reporter-htmlextra-export reports/newman-report.html
```

Or import the JSON into Postman and run it with the collection runner.

## Findings

Issues found during testing are in [`bug-reports/observed-api-issues.md`](bug-reports/observed-api-issues.md). Summary:

- `POST /booking` with missing fields returns **500** instead of a 4xx validation error.
- `DELETE /booking/{id}` for a non-existent ID returns **405** instead of 404.
- `POST /auth` with wrong credentials returns **200** with a `Bad credentials` message instead of 401.

## Notes

- The API is a shared public sandbox and its data is reset periodically, which is why tests create their own data.
- The login used (`admin` / `password123`) is the public demo credential from the API documentation.

## Tools

Postman, JavaScript (Postman test scripts), Newman, Git and GitHub.
