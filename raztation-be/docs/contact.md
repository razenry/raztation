# Contact API Spec

## Create Contact API

Endpoint: POST /api/v1/contacts

Headers:

- Authorization: Bearer `token`

Request Body:

```json
{
  "first_name": "John",
  "last_name": "Doe",
  "email": "johndoe@example.com",
  "phone": "085161772073"
}
```

Response Body Success:

```json
{
  "data": {
    "id": "1234567890",
    "first_name": "John",
    "last_name": "Doe",
    "email": "johndoe@example.com",
    "phone": "085161772073"
  }
}
```

Response Body Error:

```json
{
  "errors": "Unauthorized access"
}
```

```json
{
  "errors": "Email already registered"
}
```

```json
{
  "errors": "Email invalid format"
}
```

## Get Contact API

Endpoint: GET /api/v1/contacts/:id

Headers:

- Authorization: Bearer `token`

  Response Body Success:

```json
{
  "message": "Contact found",
  "data": {
    "id": "1234567890",
    "first_name": "John",
    "last_name": "Doe",
    "email": "johndoe@example.com",
    "phone": "085161772073"
  }
}
```

Response Body Error:

```json
{
  "errors": "Contact not found"
}
```
## Get Contact API

Endpoint: POST /api/v1/contacts

Headers:

- Authorization: Bearer `token`

Request Body:

Response Body Success:

Response Body Error:

## Search Contact API

Endpoint: POST /api/v1/contacts

Headers:

- Authorization: Bearer `token`

Request Body:

Response Body Success:

Response Body Error:

## Delete Contact API

Endpoint: POST /api/v1/contacts

Headers:

- Authorization: Bearer `token`

Request Body:

Response Body Success:

Response Body Error:
````
