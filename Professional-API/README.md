# Professional API Manual Testing (DummyJSON)

This folder contains **Manual API Testing** performed on [DummyJSON API](https://dummyjson.com/), a realistic eCommerce-style API suitable for professional testing.

## API Endpoints Tested

### Products

| Feature            | Endpoint      | Method | Notes                                   |
| ------------------ | ------------- | ------ | --------------------------------------- |
| Get All Products   | /products     | GET    | Validate status code and response array |
| Get Single Product | /products/1   | GET    | Validate status code and product ID     |
| Create Product     | /products/add | POST   | Validate returned ID and creation time  |
| Update Product     | /products/1   | PUT    | Validate updated fields                 |
| Delete Product     | /products/1   | DELETE | Validate status code 200/204            |

### Users

| Feature       | Endpoint   | Method | Notes                                   |
| ------------- | ---------- | ------ | --------------------------------------- |
| Get All Users | /users     | GET    | Validate status code and response array |
| Create User   | /users/add | POST   | Validate returned ID and creation time  |
| Update User   | /users/1   | PUT    | Validate updated fields                 |
| Delete User   | /users/1   | DELETE | Validate status code 200/204            |

## Postman Collection

- Postman collection included: `Postman Collection.json`
- All requests include **tests** for:
  - Status codes
  - Response validation
  - Field verification

## Test Cases

- Documented in: `TestCases.xlsx`
- Covers all endpoints with expected responses and results.
