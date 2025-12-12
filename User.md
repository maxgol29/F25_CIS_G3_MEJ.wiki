<a id="get-api-auth-users-user_id"></a>
## GET /api/auth/users/:user_id

<h2 align="center">Description</h2>
<p align="center">
Retrieves detailed profile information for the authenticated user.<br/>
Access is restricted to the owner of the account.<br/>
Requires a valid JWT access token.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/auth/users/1001 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

### Response - 200 OK

```json
{
  "success": true,
  "user": {
    "id": 1001,
    "first_name": "User",
    "last_name": "Test",
    "email": "user@gmail.com",
    "phone": "+1201234567",
    "roleID": 2,
    "role_name": "customer",
    "user_type": "customer",
    "street": "123 Main St",
    "building_number": "10",
    "apartment_number": "5A",
    "zip_code": "78209",
    "city": "San Antonio",
    "state": "TX",
    "country": "USA"
  }
}
```

### Response - 403 Forbidden 

```json
{
  "error": "Unauthorized"
}
```
### Response - 404 Not Found

```json
{
  "error": "User not found"
}
```

### Response - 500 Internal Server Error

```json
{
  "error": "Failed to fetch user"
}
```

--- 

<a id="post-api-users-user_id-request"></a>
## POST /api/users/:user_id/request

<h2 align="center">Description</h2>
<p align="center">
Submits a user-initiated request to update address information.<br/>
The request is logged for review and processing by the system.<br/>
Currently supports <code>update_address</code> requests.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/users/1001/request \
  -H "Content-Type: application/json" \
  -d '{
    "request_type": "update_address",
    "address_data": {
      "street": "456 New Street",
      "building_number": "22",
      "apartment_number": "3B",
      "zip_code": "78210",
      "city": "San Antonio",
      "state": "TX",
      "country": "USA"
    }
  }'
```

### Response - 200 OK 

```json
{
  "success": true,
  "message": "Address change request submitted successfully"
}
```

### Response - 400 Bad Request

```json
{
  "error": "No data provided"
}
```

### Response - 500 Internal Server Error

```json
{
  "error": "Failed to submit address change request",
  "details": "Internal server error"
}
```

---
