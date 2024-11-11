# API Documentation

This API documentation provides detailed information for our **endpoint**. Each section outlines the **HTTP method**, **endpoint**, a **description** of the operation, and the required **request body**. It also includes example `curl` commands to demonstrate how to interact with the API (or just use **Postman**).

## Registration API

- **Endpoint**: `POST /register`
- **Description**: Registers a new user (select a role between Student and Educator)
- **Request Body**:
    ```json
    {
        "username": "dev",
        "email": "dev@csudh.edu",
        "password": "MyPasssword123",
        "confirm_password": "MyPasssword123",
        "role": "student"
    }
    ```
- **Example**:
    ```bash
    curl -X POST http://localhost:4000/register -H "Content-Type: application/json" -d '{
        "username": "dev",
        "email": "dev@csudh.edu",
        "password": "MyPasssword123",
        "confirm_password": "MyPasssword123",
        "role": "student"
    }'
    ```

## Login API

- **Endpoint**: `POST /login`
- **Description**: Logs in an existing user.
- **Request Body**:
    ```json
    {
        "email": "dev@csudh.edu",
        "password": "MyPasssword123"
    }
    ```
- **Example**:
    ```bash
    curl -X POST http://localhost:4000/login -H "Content-Type: application/json" -d '{
        "email": "dev@csudh.edu",
        "password": "MyPasssword123"
    }'
    ```

## Delete API

- **Endpoint**: `DELETE /delete`
- **Description**: Deletes a user by `user_id`.
- **Request Body**:
    ```json
    {
        "password": "Password1234",
        "user_id": "1"
    }
    ```
- **Example**:
    ```bash
    curl -X DELETE http://localhost:4000/delete -H "Content-Type: application/json" -d '{
        "password": "Password1234",
        "user_id": "1"
    }'
    ```

## User API

- **Endpoint**: `GET /user/:user_id`
- **Description**: Get user by `user_id`.
- **Example**:
    ```bash
    curl -X GET http://localhost:4000/user/10
    ```
## Update Username API

- **Endpoint**: `PUT /update-username`
- **Description**: Updates the username of a user.

- **Request Body**:
    ```json
    {
        "user_id": "1",
        "token": "your_token_here",
        "username": "newUsername"
    }
    ```

- **Example**:
    ```bash
    curl -X PUT http://localhost:4000/update-username -H "Content-Type: application/json" -d '{
        "user_id": "1",
        "token": "your_token_here",
        "username": "newUsername"
    }'
    ```

 ## Update Email API

- **Endpoint**: `PUT /update-email`
- **Description**: Updates the email address of a user. For validation, the `confirm_email` field must match the `email` field.

- **Request Body**:
    ```json
    {
        "user_id": "1",
        "token": "your_token_here",
        "email": "dev@example.com",
        "confirm_email": "dev@example.com"
    }
    ```

- **Example**:
    ```bash
    curl -X PUT http://localhost:4000/update-email -H "Content-Type: application/json" -d '{
        "user_id": "1",
        "token": "your_token_here",
        "email": "dev@example.com",
        "confirm_email": "dev@example.com"
    }'
    ```

## Update Password API

- **Endpoint**: `PUT /update-password`
- **Description**: Updates the user's password and logs the user out by revoking the current token. The `confirm_password` field must match the `password` field, and a valid `token` is required for authentication.

- **Request Body**:
    ```json
    {
        "user_id": "1",
        "token": "your_token_here",
        "password": "NewPassword123",
        "confirm_password": "NewPassword123"
    }
    ```

- **Example**:
    ```bash
    curl -X PUT http://localhost:4000/update-password -H "Content-Type: application/json" -d '{
        "user_id": "1",
        "token": "your_token_here",
        "password": "NewPassword123",
        "confirm_password": "NewPassword123"
    }'
    ```
