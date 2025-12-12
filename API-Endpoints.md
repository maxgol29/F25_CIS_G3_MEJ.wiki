# Authentication

## Authentication
- [[Login|Authentication#post-api-auth-login]]
- [[Signup|Authentication#post-api-auth-signup]]

<a id="post-api-auth-signup"></a>

## POST /api/auth/signup


<h2 align="center">Description</h2>
<p align="center">
Registers a new user. Supports both <code>customer</code> and <code>owner</code> accounts.<br/>
Owner signup requires an associated <code>business_id</code>.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "first_name": "User",
    "last_name": "Test",
    "email": "user@gmail.com",
    "phone": "+1201234567",
    "password": "Password",
    "user_type": "customer",
    "business_id": null,
    "address": {
      "street": "123 Main St",
      "zip_code": "78209",
      "city": "San Antonio",
      "country": "USA"
    }
  }'
```
### Response - 201 Created

```json
{
  "message": "User created successfully",
  "user": {
    "id": 21,
    "first_name": "User",
    "last_name": "Test",
    "email": "user@gmail.com",
    "phone": "+1201234567",
    "user_type": "customer",
    "business_id": null,
    "roleID": 2
  }
}

```
### Response - 400 Bad Request

```json
{
  "error": "Missing user fields"
}
```

### Response - 500 Internal Server Error

```json
{
  "error": "Signup failed"
}
```
---

## POST /api/auth/login

<h2 align="center">Description</h2>
<p align="center">
Authenticates an existing user using email and password.<br/>
On success, issues JWT access and refresh tokens stored in <code>HTTP-only cookies</code>.<br/>
Supports both <code>customer</code> and <code>owner</code> accounts.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@gmail.com",
    "password": "Password"
  }'
```

### Response - 200 OK

```json
{
  "message": "Login successful",
  "user": {
    "id": 21,
    "first_name": "User",
    "last_name": "Test",
    "email": "user@gmail.com",
    "phone": "+1201234567",
    "user_type": "customer",
    "role": "customer",
    "business_id": null
  }
}
```
### Response - 401 Unauthorized

```json
{
  "error": "Missing credentials"
}
```

### Response - 500 Internal Server Error

```json
{
  "error": "Login failed"
}
```
---



 