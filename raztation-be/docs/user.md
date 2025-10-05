# User API Spec

## Register User API

Endpoint: POST /api/v1/users/register

Request Body:

```json
{
  "username": "Razenry",
  "password": "rahasia",
  "name": "Kafkariela Prima Rasendriya"
}
```

Response Body Success:

```json
{
  "data": {
    "username": "Razenry",
    "name": "Kafkariela Prima Rasendriya"
  }
}
```

Response Body Error:

```json
{
  "errors": "Username already registered"
}
```

## Login User API

Endpoint: POST /api/v1/users/login

Request Body:

```json
{
  "username": "Razenry",
  "password": "rahasia"
}
```

Response Body Success:

```json
{
  "data": {
    "token": "unique-token"
  }
}
```

Response Body Error:

```json
{
  "errors": "Invalid username or password"
}
```

## Update User API

Endpoint: PATCH /api/v1/users/current | PUT /api/v1/users/:id

Headers:

- Authorization: Bearer `token`

Request Body:

```json
{
  "password": "new password", // Optional
  "name": "Kafkariela Prima Rasendriya" // Optional
}
```

Response Body Success:

```json
{
  "data": {
    "username": "Razenry",
    "name": "Kafkariela Prima Rasendriya"
  }
}
```

Response Body Error:

```json
{
  "errors": "Username already registered"
}
```

## Get User API

Endpoint: GET /api/v1/users/current | GET /api/v1/users/:id

Headers:

- Authorization: Bearer `token`

Response Body Success:

```json
{
  "data": {
    "username": "Razenry",
    "name": "Kafkariela Prima Rasendriya"
  }
}
```

Response Body Error:

```json
{
  "errors": "Unauthorized access"
}
```

## Logout User API

Endpoint: DELETE /api/v1/users/logout

Headers:

- Authorization: Bearer `token`

Response Body Success:

```json
{
  "data": "User logged out successfully"
}
```

Response Body Error:

```json
{
  "errors": "Unauthorized access"
}
```
