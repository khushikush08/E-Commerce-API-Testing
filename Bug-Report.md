\# BUG REPORT

\## E-Commerce Store Management API Testing



\### Bug 1: Empty User Data Accepted by API



| Field | Details |

|---|---|

| Bug ID | BUG-001 |

| Test Case ID | TC\_API\_023 |

| Module | Users |

| API Method | POST |

| Endpoint | /users |

| Severity | Medium |

| Priority | Medium |

| Status | Open |



\*\*Description:\*\*  

The API accepts an empty user request body instead of rejecting it with a client error.



\*\*Steps to Reproduce:\*\*

1\. Open Postman.

2\. Select TC\_API\_023 – Create User with Empty Body.

3\. Send the POST request to `/users`.

4\. Observe the response status code.



\*\*Expected Result:\*\*  

The API should reject empty user data and return an appropriate 4xx status code.



\*\*Actual Result:\*\*  

The API returns HTTP 201 Created.



\*\*Observation:\*\*  

The API does not enforce the expected validation for empty user data.



\---



\### Bug 2: Invalid Email Accepted by API



| Field | Details |

|---|---|

| Bug ID | BUG-002 |

| Test Case ID | TC\_API\_024 |

| Module | Users |

| API Method | POST |

| Endpoint | /users |

| Severity | Medium |

| Priority | Medium |

| Status | Open |



\*\*Description:\*\*  

The API accepts user data containing an invalid email address instead of rejecting the request.



\*\*Steps to Reproduce:\*\*

1\. Open Postman.

2\. Select TC\_API\_024 – Create User with Invalid Email.

3\. Send the POST request using the configured invalid email test data.

4\. Observe the response status code.



\*\*Expected Result:\*\*  

The API should reject the invalid email and return an appropriate 4xx status code.



\*\*Actual Result:\*\*  

The API returns HTTP 201 Created.



\*\*Observation:\*\*  

The API does not enforce the expected email validation.



\---



\# Overall Bug Summary



| Metric | Count |

|---|---:|

| Total Bugs Identified | 2 |

| Medium Severity | 2 |

| High Severity | 0 |

| Critical Severity | 0 |

| Open | 2 |

