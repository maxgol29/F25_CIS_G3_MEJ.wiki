<a id="get-api-items"></a>
## GET /api/items

<h2 align="center">Description</h2>
<p align="center">
Retrieves a list of items available in the system.<br/>
Supports optional filtering by business, Google Place, category, and result limit.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers + Query Params)

```bash
curl -X GET "http://localhost:5000/api/items" \
  -H "Content-Type: application/json"
```

### Response - 200 OK

```json
{
  "count": 2,
  "items": [
    {
      "id": 3001,
      "businessID": 2001,
      "dish_name": "Chicken Bowl",
      "description": "Grilled chicken with rice and vegetables",
      "category": "main",
      "price": 12.99,
      "available_quantity": 25,
      "image_url": null
    },
    {
      "id": 3002,
      "businessID": 2001,
      "dish_name": "Veggie Wrap",
      "description": "Fresh vegetables wrapped in a tortilla",
      "category": "main",
      "price": 9.99,
      "available_quantity": 18,
      "image_url": null
    }
  ]
}
```

### Response - 500 Internal Server Error

```json
{
  "error": "Internal server error"
}
```
---

<a id="put-api-business-business_id-items-item_id"></a>
## PUT /api/business/:business_id/items/:item_id

<h2 align="center">Description</h2>
<p align="center">
Updates an existing item associated with a specific business.<br/>
Only provided fields will be updated.<br/>
The item must belong to the specified business.
</p>

---

### Request (Headers + Body)

```bash
curl -X PUT http://localhost:5000/api/business/2001/items/3001 \
  -H "Content-Type: application/json" \
  -d '{
    "dish_name": "Chicken Bowl Deluxe",
    "description": "Grilled chicken with rice, vegetables, and sauce",
    "category": "main",
    "price": 13.99,
    "discount_percentage": 10,
    "portion_size": "Large",
    "available_quantity": 30,
    "is_available": true
  }'
```

### Response - 200 OK

```json
{
  "success": true,
  "message": "Item updated successfully",
  "item": {
    "id": 3001,
    "businessID": 2001,
    "dish_name": "Chicken Bowl Deluxe",
    "description": "Grilled chicken with rice, vegetables, and sauce",
    "category": "main",
    "price": 13.99,
    "discount_percentage": 10.0,
    "image_url": null,
    "portion_size": "Large",
    "available_quantity": 30,
    "is_available": true,
    "created_at": "2024-11-15T10:30:00Z",
    "updated_at": "2025-01-10T14:45:00Z"
  }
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
  "error": "Failed to update item"
}
```
---
 