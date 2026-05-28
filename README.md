# Reqres API Testing Project using Postman

## Project Overview

This project demonstrates API testing using Postman on the Reqres public API.
The collection includes CRUD operation testing (GET, POST, PUT, DELETE) along with automated validation scripts written in JavaScript.

The goal of this project is to practice:

* API testing
* Response validation
* Environment variables
* Dynamic data handling
* Postman scripting
* Basic automation concepts

---

## Tools & Technologies

* Postman
* JavaScript (Postman Test Scripts)
* Reqres API

---

## API Requests Covered

### 1. GET Users Request

* Fetch users from page 2
* Validate:

  * Status code = 200
  * Response time < 1000ms
  * Correct page number
  * User email exists

### 2. POST User Request

* Create a new user
* Validate:

  * Status code = 201
  * User creation response data

### 3. PUT User Request

* Update existing user details
* Validate:

  * Status code = 200

### 4. DELETE User Request

* Delete a user
* Validate:

  * Status code = 204

### 5. Dynamic User ID Storage

* Extract user ID from API response
* Store using Postman environment variables

Example:

```javascript
pm.environment.set("user_id", jsonData.data[0].id);
```

---

## Features

* Automated API validation
* Dynamic variable handling
* CRUD API testing
* Response assertions
* Performance validation using response time checks

---

## Skills Demonstrated

* API Testing
* Postman Collections
* Test Automation Basics
* JavaScript Assertions
* Environment Variables
* JSON Parsing

---

## Future Improvements

* Negative test cases
* Schema validation
* Collection Runner integration
* Data-driven testing
* Authentication testing

---

## Author

Varun Rana
