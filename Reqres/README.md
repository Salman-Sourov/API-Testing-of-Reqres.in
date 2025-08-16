---

## **2️⃣ Reqres/README.md**

```markdown
# Reqres.in Manual API Testing

This folder contains **Manual API Testing** done on [Reqres.in](https://reqres.in/), a beginner-friendly API for CRUD operations.

## API Endpoints Tested

| Feature         | Endpoint          | Method |
| --------------- | ----------------- | ------ |
| List Users      | /api/users?page=2 | GET    |
| Get Single User | /api/users/2      | GET    |
| Create User     | /api/users        | POST   |
| Update User     | /api/users/2      | PUT    |
| Delete User     | /api/users/2      | DELETE |

## Postman Collection

- Postman collection included: `Postman Collection.json`
- Contains all requests with **basic tests** for:
  - Status codes
  - Response validation

## Test Cases

- Test cases are documented in: `TestCases.xlsx`
- Each test case includes:
  - Endpoint
  - Request body (if applicable)
  - Expected response
  - Status (Pass/Fail)
```
