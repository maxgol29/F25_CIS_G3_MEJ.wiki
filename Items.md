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