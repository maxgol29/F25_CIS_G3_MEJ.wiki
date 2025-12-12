<a id="post-api-orders-create"></a>
## POST /api/orders/create

<h2 align="center">Description</h2>
<p align="center">
Creates a new order for a specified business.<br/>
Supports multiple items, optional promo codes, and multiple payment methods.<br/>
Automatically calculates and stores payment and order details.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/orders/create \
  -H "Content-Type: application/json" \
  -d '{
    "userID": 1001,
    "businessID": 2001,
    "items": [
      {
        "itemID": 3001,
        "quantity": 2,
        "price": 12.99
      },
      {
        "itemID": 3002,
        "quantity": 1,
        "price": 9.99
      }
    ],
    "subtotal": 35.97,
    "discountAmount": 5.00,
    "taxAmount": 3.15,
    "processingFee": 1.50,
    "total_amount": 35.62,
    "promoCodeId": 4001,
    "paymentMethodType": "card",
    "cardToken": "tok_test_visa",
    "cardholderName": "User Test",
    "lastFourDigits": "4242",
    "expirationMonth": 12,
    "expirationYear": 2027
  }'
```

### Response - 200 OK
```json
{
  "message": "Order created successfully",
  "order": {
    "id": 5001,
    "userID": 1001,
    "businessID": 2001,
    "paymentMethodID": 6001,
    "status": "pending",
    "subtotal": 35.97,
    "discount_amount": 5.0,
    "tax_amount": 3.15,
    "processing_fee": 1.5,
    "total_amount": 35.62,
    "created_at": "2025-01-15T14:30:00Z"
  }
}
```

### Response - 400 Bad Request
```json
{
  "error": "Missing required field: items"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to create order",
  "details": "Internal server error"
}
```

---

<a id="get-api-orders-order_id"></a>
## GET /api/orders/:order_id

<h2 align="center">Description</h2>
<p align="center">
Retrieves detailed information for a specific order.<br/>
Includes order summary, items, payment method, and business address details.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/orders/5001 \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "order": {
    "id": 5001,
    "userID": 1001,
    "businessID": 2001,
    "paymentMethodID": 6001,
    "status": "completed",
    "subtotal": 35.97,
    "discount_amount": 5.0,
    "tax_amount": 3.15,
    "processing_fee": 1.5,
    "total_amount": 35.62,
    "created_at": "2025-01-15T14:30:00Z",
    "payment_method": "card",
    "business": {
      "address": {
        "street": "123 Market St",
        "building_number": "10",
        "apartment_number": "5A",
        "zip_code": "78209",
        "city": "San Antonio",
        "state": "TX",
        "country": "USA"
      }
    },
    "items": [
      {
        "id": 7001,
        "itemId": 3001,
        "dishName": "Chicken Bowl",
        "quantity": 2,
        "price": 12.99,
        "discountPercentage": 0
      },
      {
        "id": 7002,
        "itemId": 3002,
        "dishName": "Veggie Wrap",
        "quantity": 1,
        "price": 9.99,
        "discountPercentage": 0
      }
    ]
  }
}
```

### Response - 404 Not Found
```json
{
  "error": "Order not found"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch order",
  "details": "Internal server error"
}
```

---

<a id="get-api-orders-user-user_id"></a>
## GET /api/orders/user/:user_id

<h2 align="center">Description</h2>
<p align="center">
Retrieves the order history for a specific user.<br/>
Results are ordered by most recent orders first.<br/>
Supports an optional limit to restrict the number of returned records.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET "http://localhost:5000/api/orders/user/1001?limit=10" \
  -H "Content-Type: application/json"
```
### Response - 200 OK
```json
{
  "success": true,
  "count": 2,
  "orders": [
    {
      "id": 5002,
      "businessID": 2001,
      "businessName": "Test Coffee Shop",
      "status": "completed",
      "subtotal": 18.99,
      "discount_amount": 0.0,
      "tax_amount": 1.52,
      "total_amount": 20.51,
      "created_at": "2025-01-14T11:20:00Z",
      "items": [
        {
          "name": "Veggie Wrap",
          "quantity": 1
        }
      ]
    },
    {
      "id": 5001,
      "businessID": 2001,
      "businessName": "Test Coffee Shop",
      "status": "completed",
      "subtotal": 35.97,
      "discount_amount": 5.0,
      "tax_amount": 3.15,
      "total_amount": 35.62,
      "created_at": "2025-01-15T14:30:00Z",
      "items": [
        {
          "name": "Chicken Bowl",
          "quantity": 2
        },
        {
          "name": "Veggie Wrap",
          "quantity": 1
        }
      ]
    }
  ]
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch orders",
  "details": "Internal server error"
}
```

---

<a id="get-api-orders-business-business_id"></a>
## GET /api/orders/business/:business_id

<h2 align="center">Description</h2>
<p align="center">
Retrieves the order history for a specific business.<br/>
Orders are returned in descending order by creation date.<br/>
Supports an optional limit to restrict the number of returned records.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET "http://localhost:5000/api/orders/business/2001?limit=10" \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "count": 2,
  "orders": [
    {
      "id": 5003,
      "userID": 1001,
      "status": "completed",
      "subtotal": 22.99,
      "discount_amount": 0.0,
      "tax_amount": 1.84,
      "total_amount": 24.83,
      "created_at": "2025-01-16T10:15:00Z",
      "items": [
        {
          "dish_name": "Veggie Wrap",
          "quantity": 2,
          "unit_price": 9.99
        }
      ]
    },
    {
      "id": 5001,
      "userID": 1001,
      "status": "completed",
      "subtotal": 35.97,
      "discount_amount": 5.0,
      "tax_amount": 3.15,
      "total_amount": 35.62,
      "created_at": "2025-01-15T14:30:00Z",
      "items": [
        {
          "dish_name": "Chicken Bowl",
          "quantity": 2,
          "unit_price": 12.99
        },
        {
          "dish_name": "Veggie Wrap",
          "quantity": 1,
          "unit_price": 9.99
        }
      ]
    }
  ]
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch orders",
  "details": "Internal server error"
}
```

--- 
<a id="put-api-orders-order_id-status"></a>
## PUT /api/orders/:order_id/status

<h2 align="center">Description</h2>
<p align="center">
Updates the status of an existing order.<br/>
The new status must be provided in the request body.<br/>
This operation immediately persists the status change.
</p>

---

### Request (Headers + Body)

```bash
curl -X PUT http://localhost:5000/api/orders/5001/status \
  -H "Content-Type: application/json" \
  -d '{
    "status": "completed"
  }'
``` 

```

### Response - 200 OK
```json
{
  "success": true,
  "message": "Order status updated to completed",
  "order": {
    "id": 5001,
    "status": "completed"
  }
}
```

### Response - 400 Bad Request
```json
{
  "error": "Missing required field: status"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to update order status",
  "details": "Internal server error"
}
```

---
<a id="get-api-orders-order_id-qr-code"></a>
## GET /api/orders/:order_id/qr-code

<h2 align="center">Description</h2>
<p align="center">
Generates a QR code for a specific order.<br/>
The QR code encodes a URL pointing to the order details endpoint.<br/>
Returned as a Base64-encoded PNG image.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/orders/5001/qr-code \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "order_id": 5001,
  "qr_code": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
  "order_url": "http://localhost:5000/orders/5001"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to generate QR code",
  "details": "Internal server error"
}
```

---