# Hotel Booking API Testing

A Postman-based REST API testing project for the Restful Booker demo API.

## Project scope
- Health check
- Authentication token generation
- Create booking
- Retrieve booking by ID
- Update booking (PUT)
- Partial update booking (PATCH)
- Delete booking
- Negative testing

## API under test
`https://restful-booker.herokuapp.com`

## Tools
- Postman
- JavaScript (Postman test scripts)
- Git and GitHub

## Repository structure

```
collections/       Exported Postman collection (to be added)
environments/      Sanitized Postman environment template
test-cases/        Test scenarios and expected results
bug-reports/       Unexpected API behavior observed during execution
reports/           Execution summary
screenshots/       Evidence screenshots (optional)
```

## Test execution notes
The requests were executed manually in Postman. Observed results supplied during project execution are documented in `reports/test-execution-summary.md`.

Some negative scenarios returned unexpected server responses. These are recorded as observations rather than being marked as passed.

## Importing the project
1. Import the Postman collection from `collections/` after the exported collection file is added.
2. Import `environments/hotel-booking-environment.template.json`.
3. Set the environment variables locally. Do not commit live tokens or credentials.
4. Run the collection and review the response and test results.

## Security
Never commit authentication tokens, passwords, or other secrets. The environment file in this repository is a placeholder template.
