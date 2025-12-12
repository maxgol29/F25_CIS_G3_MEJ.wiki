<a id="post-api-promo-create"></a>
## POST /api/promo/create

<h2 align="center">Description</h2>
<p align="center">
Creates a new promotional code for a specific business.<br/>
Supports different promo types, optional expiration, usage limits, and item-level targeting.<br/>
If no items are specified, the promo applies to all items.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/promo/create \
  -H "Content-Type: application/json" \
  -d '{
    "businessID": 2001,
    "typeID": 1,
    "code": "SAVE10",
    "description": "10% off entire order",
    "expiration_date": "2025-02-28",
    "max_uses": 100,
    "item_ids": [],
    "is_active": true
  }'
```

### Response - 200 OK
```json
{
  "message": "Promo code created successfully",
  "promo": {
    "id": 4001,
    "businessID": 2001,
    "typeID": 1,
    "code": "SAVE10",
    "description": "10% off entire order",
    "expiration_date": "2025-02-28",
    "max_uses": 100,
    "current_uses": 0,
    "is_active": true,
    "applies_to_all_items": true,
    "created_at": "2025-01-20T10:15:00Z",
    "updated_at": "2025-01-20T10:15:00Z"
  }
}
```

### Response - 400 Bad Request
```json
{
  "error": "Missing required field: code"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to create promo code",
  "details": "Internal server error"
}
```

--- 

<a id="get-api-promo-types"></a>
## GET /api/promo/types

<h2 align="center">Description</h2>
<p align="center">
Retrieves the list of available promo code types.<br/>
Each type defines how a promo is applied during order calculations.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers)

```bash
curl -X GET http://localhost:5000/api/promo/types \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "count": 2,
  "promo_types": [
    {
      "id": 1,
      "description": "Percentage discount"
    },
    {
      "id": 2,
      "description": "Fixed amount discount"
    }
  ]
}
```


### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch promo types",
  "details": "Internal server error"
}
```

---

<a id="get-api-promo-business-business_id"></a>
## GET /api/promo/business/:business_id

<h2 align="center">Description</h2>
<p align="center">
Retrieves all promotional codes associated with a specific business.<br/>
Includes promo details, discount configuration, and applicable items.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/promo/business/2001 \
  -H "Content-Type: application/json"
```
### Response - 200 OK
```json
{
  "success": true,
  "count": 2,
  "promos": [
    {
      "id": 4001,
      "businessID": 2001,
      "typeID": 1,
      "code": "SAVE10",
      "description": "10% off entire order",
      "expiration_date": "2025-02-28",
      "max_uses": 100,
      "current_uses": 12,
      "is_active": true,
      "type_name": "Percentage discount",
      "discount_percentage": 10.0,
      "discount_fixed_amount": null,
      "applies_to_all_items": true,
      "items": [],
      "created_at": "2025-01-20T10:15:00Z",
      "updated_at": "2025-01-22T09:40:00Z"
    },
    {
      "id": 4002,
      "businessID": 2001,
      "typeID": 2,
      "code": "OFF5",
      "description": "$5 off selected items",
      "expiration_date": null,
      "max_uses": 50,
      "current_uses": 7,
      "is_active": true,
      "type_name": "Fixed amount discount",
      "discount_percentage": null,
      "discount_fixed_amount": 5.0,
      "applies_to_all_items": false,
      "items": [
        {
          "id": 3001,
          "name": "Chicken Bowl",
          "price": 12.99
        }
      ],
      "created_at": "2025-01-18T14:20:00Z",
      "updated_at": "2025-01-22T10:05:00Z"
    }
  ]
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch promos",
  "details": "Internal server error"
}
```

---

<a id="get-api-promo-promo_id-business-business_id-usage"></a>
## GET /api/promo/:promo_id/business/:business_id/usage

<h2 align="center">Description</h2>
<p align="center">
Retrieves the usage history of a specific promo code for a given business.<br/>
Includes user, order, and discount information for each usage instance.<br/>
Results are ordered by most recent usage first.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/promo/4001/business/2001/usage \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "business_id": 2001,
  "promo_id": 4001,
  "count": 2,
  "usage": [
    {
      "id": 8001,
      "promoID": 4001,
      "userID": 1001,
      "orderID": 5001,
      "user_email": "user@gmail.com",
      "user_name": "User Test",
      "discount_amount": 5.0,
      "used_at": "2025-01-15T14:30:00Z"
    },
    {
      "id": 8002,
      "promoID": 4001,
      "userID": 1001,
      "orderID": 5003,
      "user_email": "user@gmail.com",
      "user_name": "User Test",
      "discount_amount": 3.0,
      "used_at": "2025-01-16T10:15:00Z"
    }
  ]
}
```

### Response - 404 Not Found
```json
{
  "error": "Promo usage not found"
}
```
### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch promo usage",
  "details": "Internal server error"
}
```
---

<a id="get-api-promo-business-business_id-promos-usage"></a>
## GET /api/promo/business/:business_id/promos/usage

<h2 align="center">Description</h2>
<p align="center">
Retrieves the usage history for all promo codes associated with a specific business.<br/>
Includes promo, user, order, and discount details for each usage record.<br/>
Results are ordered by most recent usage first.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/promo/business/2001/promos/usage \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "business_id": 2001,
  "count": 3,
  "usage": [
    {
      "id": 9001,
      "promoID": 4001,
      "promo_code": "SAVE10",
      "promo_description": "10% off entire order",
      "userID": 1001,
      "orderID": 5001,
      "user_email": "user@gmail.com",
      "user_name": "User Test",
      "discount_amount": 5.0,
      "used_at": "2025-01-15T14:30:00Z"
    },
    {
      "id": 9002,
      "promoID": 4002,
      "promo_code": "OFF5",
      "promo_description": "$5 off selected items",
      "userID": 1001,
      "orderID": 5003,
      "user_email": "user@gmail.com",
      "user_name": "User Test",
      "discount_amount": 5.0,
      "used_at": "2025-01-16T10:15:00Z"
    },
    {
      "id": 9003,
      "promoID": 4001,
      "promo_code": "SAVE10",
      "promo_description": "10% off entire order",
      "userID": 1001,
      "orderID": 5004,
      "user_email": "user@gmail.com",
      "user_name": "User Test",
      "discount_amount": 3.5,
      "used_at": "2025-01-17T09:05:00Z"
    }
  ]
}
```

### Response - 404 Not Found
```json
{
  "error": "Promo usage not found"
}
```
### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch promos usage",
  "details": "Internal server error"
}
```
---

<a id="post-api-promo-validate"></a>
## POST /api/promo/validate

<h2 align="center">Description</h2>
<p align="center">
Validates a promo code and calculates the applicable discount.<br/>
Supports percentage-based and fixed-amount promo types.<br/>
Returns the calculated discount amount based on the provided subtotal.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/promo/validate \
  -H "Content-Type: application/json" \
  -d '{
    "code": "SAVE10",
    "subtotal": 35.97
  }'
```

### Response - 200 OK
```json
{
  "promo_id": 4001,
  "success": true,
  "discount_amount": 3.6,
  "discount_percentage": 10,
  "message": "Promo applied: $3.60 off"
}
```
### Response - 400 Bad Request
```json
{
  "error": "Missing promo code"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to validate promo code",
  "details": "Internal server error"
}
```

---

<a id="get-api-promo-users-user_id-savings"></a>
## GET /api/promo/users/:user_id/savings

<h2 align="center">Description</h2>
<p align="center">
Retrieves the total savings accumulated by a specific user from applied promo codes.<br/>
Savings are calculated based on all completed orders where promos were used.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/promo/users/1001/savings \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "total_savings": 18.5
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch savings data",
  "details": "Internal server error"
}
```

---

