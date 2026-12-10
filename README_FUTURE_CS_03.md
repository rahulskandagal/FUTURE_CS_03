# FUTURE_CS_03 — API Security Risk Analysis

**Internship:** Future Interns — Cyber Security  
**Task:** 3 — API Security Risk Analysis  
**Author:** Rahul S Kandagal  
**Repository:** `FUTURE_CS_03`

## Overview

This project documents a security review of a public test/demo API. The review is intended to identify insecure API endpoints, data-exposure risks, authentication and authorization weaknesses, missing rate limiting, and input-validation gaps.

> **Evidence integrity:** Replace every bracketed field and mark a risk as a finding only after reproducing it. Do not report an untested weakness as confirmed. Add screenshots or sanitized Postman exports as evidence.

## Objectives

- Review API endpoints and HTTP methods.
- Examine authentication and authorization controls.
- Check whether responses expose unnecessary or sensitive data.
- Review input validation and error handling.
- Observe rate-limiting behavior using a small, controlled number of requests.
- Explain impact and practical remediation in clear language.

## Scope and authorization

- **API / provider:** [Enter API name]
- **Base URL:** [Enter base URL]
- **Test environment:** Public test/demo API only
- **Date of testing:** [YYYY-MM-DD]
- **Tools:** Postman or Insomnia; browser Developer Tools
- **Out of scope:** Production systems without written permission, destructive requests, denial-of-service testing, credential theft, and access to real users' data.

## Test approach

1. Record the API base URL, documentation, endpoints, and expected access requirements.
2. Send normal requests and record status codes, response headers, and response bodies.
3. Compare authenticated and unauthenticated behavior where the test API supports authentication.
4. Check object-level access only with accounts and records explicitly provided for testing.
5. Submit safe boundary and malformed inputs to evaluate validation.
6. Send a small number of repeated requests to observe whether rate limiting is present. Do not stress the service.
7. Record each observation with a timestamp and sanitized evidence.

## Test cases and results

Complete this table from actual Postman/Insomnia observations.

| ID     | Area                  | Test                                                      | Result                        |
| ------ | --------------------- | --------------------------------------------------------- | ----------------------------- |
| API-01 | Endpoint inventory    | List documented endpoints and methods                     | [Not tested / Pass / Finding] |
| API-02 | Authentication        | Request a protected endpoint without credentials          | [Not tested / Pass / Finding] |
| API-03 | Authorization         | Check access to another test user's permitted test object | [Not tested / Pass / Finding] |
| API-04 | Data exposure         | Review response fields for unnecessary data               | [Not tested / Pass / Finding] |
| API-05 | Input validation      | Try safe invalid, missing, and boundary inputs            | [Not tested / Pass / Finding] |
| API-06 | Rate limiting         | Make a small, controlled sequence of requests             | [Not tested / Pass / Finding] |
| API-07 | Error handling        | Review errors for stack traces or internal details        | [Not tested / Pass / Finding] |
| API-08 | HTTP/security headers | Review supported security-related response headers        | [Not tested / Pass / Finding] |

## Findings

For every confirmed issue, create a separate entry using this format:

### [F-01] [Finding title]

- **Endpoint / method:** [e.g. GET /resource]
- **Severity:** [Critical / High / Medium / Low / Informational]
- **Status:** [Confirmed / Not reproduced]
- **Evidence:** [Screenshot filename, response status, and sanitized observation]
- **Risk:** [What control is missing or ineffective]
- **Impact:** [What an attacker could realistically achieve]
- **Recommendation:** [Specific remediation]
- **Retest result:** [Pending / Fixed / Still reproducible]

Do not include API keys, access tokens, passwords, personal data, or other secrets in screenshots or repository files.

## Repository structure

```text
FUTURE_CS_03/
├── README.md
├── API_Security_Report.pdf
├── api_tests/
│   └── test_results.md
└── screenshots/
    └── [sanitized evidence screenshots]
```

## How to reproduce

1. Open Postman or Insomnia.
2. Create a request for the documented test endpoint.
3. Set the HTTP method and headers as described in `api_tests/test_results.md`.
4. Send the request and compare the observed response with the expected behavior.
5. Save sanitized screenshots in `screenshots/`.

## Conclusion

This repository is a documentation framework for the API Security Risk Analysis task. Final conclusions and severity ratings must be based on recorded, reproducible test evidence. Update the report and test-results file before submitting.

## Disclaimer

Testing is limited to authorized public test/demo resources. This work is educational and does not claim that an API is vulnerable unless the issue was actually observed and documented.
