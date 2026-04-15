# API Testing Portfolio - Postman (Contact List API)

## Overview
This project demonstrates API testing using Postman for a Contact List application. It includes both **positive and negative test scenarios** covering authentication, contact management (CRUD operations), and validation checks.

The goal of this project is to demonstrate:
- API functional testing
- Negative testing and error handling validation
- Token-based authentication testing
- Data chaining using environment variables
- Assertion writing using Postman test scripts

---

## Tools & Technologies
- Postman
- JavaScript (Postman test scripts)

---

## API Under Test
Contact List API  
Base URL: `https://thinking-tester-contact-list.herokuapp.com`

---


---

## Test Coverage

### Positive Scenarios
- User Registration (Valid credentials)
- User Login (Valid credentials)
- Add Contact
- Update Contact
- Get Contact by ID
- Get All Contacts
- Delete Contact
- Data validation for API responses

### Negative Scenarios
- Unauthorized contact creation
- Missing required fields
- Invalid email format
- Invalid birthday format
- Duplicate email registration
- Invalid contact ID
- Accessing deleted contact

---

## How to Run This Project

### 1. Import Collection
- Open Postman
- Click Import
- Upload:
  `contact-list-api.postman_collection.json`

### 2. Set Environment Variables
Create environment with:
baseURL = https://thinking-tester-contact-list.herokuapp.com

- regEmail = your_email
- regPassword = your_password
- authToken = (auto generated)
- contactId = (auto generated)


### 3. Run Collection
- Use Collection Runner in Postman
- Execute full suite in sequence

---

## Future Improvements
This API testing project currently demonstrates core Postman-based functional and negative testing for the Contact List API. 
However, several enhancements can be made to improve automation, scalability, and overall test coverage.

- Automation with Newman CLI to enable execution of the test suite without manual Postman interaction.
- CI/CD Integration with GitHub Actions or Jenkins to run API tests automatically on every code push or pull request.
- Expanded Test Coverage with additional edge case testing (boundary values, null/empty inputs), pagination and filtering tests.
- Implement JSON schema validation for all API responses to ensure consistent response structure. 
- Data-Driven Testing
