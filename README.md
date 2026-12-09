# E-Commerce Store Management API Testing

## Project Overview

This project focuses on testing REST APIs of an E-Commerce Store Management system using Postman and Newman.

The project covers API functionality, HTTP methods, status codes, response validation, positive and negative test scenarios, and automated test execution.

## Tools and Technologies

- Postman – API testing and collection management
- Newman – Command-line collection execution
- JavaScript – Writing test scripts and assertions
- FakeStore API – Demo REST API
- HTML Extra Reporter – Generating test execution reports
- GitHub – Project hosting and documentation

## API Modules Tested

| Module | Testing Coverage |
|---|---|
| Products | Retrieve products, categories, and individual product details |
| Carts | Retrieve, create, and update cart information |
| Users | Retrieve, create, update, and delete user information |
| Authentication | Valid login, invalid login, and missing credentials |

## Testing Types

- Positive Testing
- Negative Testing
- Status Code Validation
- Response Body Validation
- JSON Validation
- Response Time Validation
- API Functional Testing

## Project Execution Summary

| Metric | Result |
|---|---:|
| Total Requests | 30 |
| Total Assertions | 92 |
| Passed Assertions | 90 |
| Failed Assertions | 2 |
| Skipped Tests | 0 |
| Request Errors | 0 |
| Average Response Time | 285 ms |
| Execution Duration | 11.6 seconds |

**Assertion Pass Percentage: 97.83%**

## Identified Issues

Two negative test scenarios identified validation limitations in the demo API:

1. Empty user data was accepted with HTTP 201.
2. Invalid email data was accepted with HTTP 201.

These observations are documented in the Bug Reports folder.

## How to Run the Project

### Step 1: Install Node.js

Install Node.js and verify the installation:

```bash
node -v
npm -v
```

### Step 2: Install Newman

```bash
npm install -g newman
```

### Step 3: Install HTML Extra Reporter

```bash
npm install -g newman-reporter-htmlextra
```

### Step 4: Run the Collection

```bash
newman run "Postman/E-Commerce-Collection.json" -e "Postman/E-Commerce-Environment.json"
```

### Step 5: Generate HTML Report

```bash
newman run "Postman/E-Commerce-Collection.json" -e "Postman/E-Commerce-Environment.json" -r cli,htmlextra --reporter-htmlextra-export "Test-Reports/API-Test-Report.html"
```

## Project Structure

```text
E-Commerce-API-Testing/
│
├── Bug-Reports/
│   └── Bug-Report.md
│
├── Postman/
│   ├── E-Commerce-Collection.json
│   └── E-Commerce-Environment.json
│
├── Screenshots/
│   ├── 01-Postman-Collection.png
│   ├── 02-Products-Testing.png
│   ├── 03-Authentication-Testing.png
│   ├── 04-Newman-Full-Execution.png
│   └── 05-HTML-Report.png
│
├── Test-Cases/
│   └── Product_Test_Data.csv
│
├── Test-Reports/
│   ├── API-Test-Report.html
│   └── Test-Execution-Summary.md
│
└── README.md
```

## Learning Outcomes

- Understanding REST API testing.
- Working with HTTP methods and status codes.
- Creating and organizing Postman collections.
- Writing JavaScript assertions.
- Performing positive and negative testing.
- Automating API test execution using Newman.
- Generating HTML test reports.
- Documenting observed API validation issues.

## API Used

FakeStore API: https://fakestoreapi.com

## Disclaimer

FakeStore API is a demo API used for learning and testing purposes. The reported validation limitations reflect the observed behavior of this demo service and should not automatically be interpreted as production application defects.

---

## Screenshots

### 1. Postman Collection
![Postman Collection](Screenshots/01-Postman-Collection.png)

### 2. Products API Testing
![Products Testing](Screenshots/02-Products-Testing.png)

### 3. Authentication Testing
![Authentication Testing](Screenshots/03-Authentication-Testing.png)

### 4. Newman Full Execution
![Newman Execution](Screenshots/04-Newman-Full-Execution.png)

### 5. Newman HTML Report
![HTML Report](Screenshots/05-HTML-Report.png)

---

## Test Execution Report

The complete HTML test execution report is available here:

[View API Test Report](Test-Reports/API-Test-Report.html)

[View Test Execution Summary](Test-Reports/Test-Execution-Summary.md)
