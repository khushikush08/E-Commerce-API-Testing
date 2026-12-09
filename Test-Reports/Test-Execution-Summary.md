# TEST EXECUTION SUMMARY
## E-Commerce Store Management API Testing

---

### 1. Project Overview

This project focuses on testing the REST APIs of an E-Commerce Store Management system using Postman and Newman.

### 2. Execution Details

| Parameter | Result |
|---|---|
| Collection | E-Commerce Store Management API Testing |
| Environment | E-Commerce Testing Environment |
| Total Requests | 30 |
| Total Iterations | 1 |
| Test Scripts | 51 |
| Prerequest Scripts | 1 |
| Total Assertions | 92 |
| Passed Assertions | 90 |
| Failed Assertions | 2 |
| Skipped Tests | 0 |
| Request Errors | 0 |
| Average Response Time | 285 ms |
| Total Execution Time | 11.6 seconds |

### 3. Test Results

**Assertion Pass Percentage: 97.83%**

| Result | Count |
|---|---:|
| Passed | 90 |
| Failed | 2 |
| Skipped | 0 |

### 4. Failed Test Cases

| Test Case ID | Description | Actual Result |
|---|---|---|
| TC_API_023 | Create User with Empty Body | HTTP 201 |
| TC_API_024 | Create User with Invalid Email | HTTP 201 |

### 5. Conclusion

The E-Commerce API testing execution completed with 30 requests and no request-level errors.

Out of 92 assertions, 90 passed and 2 failed.

The two failed assertions identified validation limitations in the FakeStore demo API related to empty user data and invalid email input.

The results demonstrate the execution of positive and negative API test scenarios using Postman and Newman.

---

**Project:** E-Commerce Store Management API Testing  
**Testing Tools:** Postman and Newman  
**API:** FakeStore API
