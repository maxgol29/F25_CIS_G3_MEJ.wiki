<a id="post-api-businesses-save-from-places"></a>
## POST /api/businesses/save-from-places

<h2 align="center">Description</h2>
<p align="center">
Saves business data retrieved from the Google Places API into the system.<br/>
Existing businesses are skipped to prevent duplication.<br/>
Processes multiple businesses in a single request.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/businesses/save-from-places \
  -H "Content-Type: application/json" \
  -d '{
    "businesses": [
      {
        "google_place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
        "name": "Test Coffee Shop",
        "address": "123 Market St, San Antonio, TX",
        "latitude": 29.4241,
        "longitude": -98.4936,
        "category": "cafe",
        "rating": 4.5
      },
      {
        "google_place_id": "ChIJrTLr-GyuEmsRBfy61i59si0",
        "name": "Test Burger Place",
        "address": "456 Main St, San Antonio, TX",
        "latitude": 29.4250,
        "longitude": -98.4950,
        "category": "restaurant",
        "rating": 4.2
      }
    ]
  }'
```

### Response - 200 OK
```json
{
  "message": "Businesses processed",
  "saved": 1,
  "skipped": 1,
  "errors": []
}
```

### Response - 400 Bad Request
```json
{
  "error": "No businesses provided"
}
```


### Response - 500 Internal Server Error
```json
{
  "error": "Failed to save businesses",
  "details": "Internal server error"
}
```

--- 


<a id="get-api-businesses-get-all"></a>
## GET /api/businesses/get-all

<h2 align="center">Description</h2>
<p align="center">
Retrieves a list of all businesses stored in the system.<br/>
Supports an optional limit to restrict the number of returned records.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers + Query Params)

```bash
curl -X GET "http://localhost:5000/api/businesses/get-all?limit=5" \
  -H "Content-Type: application/json"
```
### Response - 200 OK
```json
{
  "count": 2,
  "businesses": [
    {
      "id": 2001,
      "name": "Test Coffee Shop",
      "google_place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
      "address": "123 Market St, San Antonio, TX",
      "latitude": 29.4241,
      "longitude": -98.4936,
      "category": "cafe",
      "is_active": true,
      "created_at": "2024-11-10T09:15:00Z"
    },
    {
      "id": 2002,
      "name": "Test Burger Place",
      "google_place_id": "ChIJrTLr-GyuEmsRBfy61i59si0",
      "address": "456 Main St, San Antonio, TX",
      "latitude": 29.4250,
      "longitude": -98.4950,
      "category": "restaurant",
      "is_active": true,
      "created_at": "2024-11-12T14:40:00Z"
    }
  ]
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch businesses",
  "details": "Internal server error"
}
```
---

<a id="get-api-businesses-business_id"></a>
## GET /api/businesses/:business_id

<h2 align="center">Description</h2>
<p align="center">
Retrieves detailed information for a specific business.<br/>
Only active businesses are returned.<br/>
This endpoint is publicly accessible.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/businesses/2001 \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "business": {
    "id": 2001,
    "name": "Test Coffee Shop",
    "type": "cafe",
    "google_place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
    "rating": 4.5,
    "total_reviews": 128,
    "opening_hours": "Mon–Fri 7:00–18:00",
    "phone": "+1201234567",
    "website": "https://testcoffeeshop.com",
    "is_active": true,
    "created_at": "2024-11-10T09:15:00Z"
  }
}
```
### Response - 404 Not Found
```json
{
  "error": "Business not found"
}
```
### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch business",
  "details": "Internal server error"
}
```

---

<a id="get-api-businesses-business_id-items"></a>
## GET /api/businesses/:business_id/items

<h2 align="center">Description</h2>
<p align="center">
Retrieves all items associated with a specific business.<br/>
Items are ordered by category and dish name.<br/>
Results may be served from cache for improved performance.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/businesses/2001/items \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "count": 2,
  "items": [
    {
      "id": 3001,
      "BusinessID": 2001,
      "dish_name": "Chicken Bowl",
      "description": "Grilled chicken with rice and vegetables",
      "category": "main",
      "price": 12.99,
      "discount_percentage": 0,
      "image_url": null,
      "ingredients": null,
      "cooking_method": null,
      "portion_size": "Regular",
      "available_quantity": 25,
      "is_available": true,
      "created_at": "2024-11-15T10:30:00Z",
      "updated_at": "2025-01-10T16:20:00Z"
    },
    {
      "id": 3002,
      "BusinessID": 2001,
      "dish_name": "Veggie Wrap",
      "description": "Fresh vegetables wrapped in a tortilla",
      "category": "main",
      "price": 9.99,
      "discount_percentage": 0,
      "image_url": null,
      "ingredients": null,
      "cooking_method": null,
      "portion_size": "Regular",
      "available_quantity": 18,
      "is_available": true,
      "created_at": "2024-11-16T11:45:00Z",
      "updated_at": "2025-01-10T16:25:00Z"
    }
  ]
}
```

### Response - 404 Not Found
```json
{
  "error": "Business not found"
}
```
### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch items",
  "details": "Internal server error"
}
```
---

<a id="get-api-businesses-business-business_id-items-popular"></a>
## GET /api/businesses/business/:business_id/items/popular

<h2 align="center">Description</h2>
<p align="center">
Retrieves the most popular items for a specific business.<br/>
Popularity is determined by order frequency and total quantity sold.<br/>
Results may be cached to improve performance.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/businesses/business/2001/items/popular \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "business_id": 2001,
  "count": 2,
  "items": [
    {
      "id": 3001,
      "dish_name": "Chicken Bowl",
      "description": "Grilled chicken with rice and vegetables",
      "category": "main",
      "price": 12.99,
      "discount_percentage": 0.0,
      "image_url": null,
      "portion_size": "Regular",
      "is_available": true,
      "times_ordered": 42,
      "total_quantity_sold": 58
    },
    {
      "id": 3002,
      "dish_name": "Veggie Wrap",
      "description": "Fresh vegetables wrapped in a tortilla",
      "category": "main",
      "price": 9.99,
      "discount_percentage": 0.0,
      "image_url": null,
      "portion_size": "Regular",
      "is_available": true,
      "times_ordered": 27,
      "total_quantity_sold": 33
    }
  ]
}
```

### Response - 404 Not Found
```json
{
  "error": "Business not found"
}
```
### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch items",
  "details": "Internal server error"
}
```

---

<a id="get-api-businesses-business-business_id-orders-daily"></a>
## GET /api/businesses/business/:business_id/orders/daily

<h2 align="center">Description</h2>
<p align="center">
Retrieves a daily summary of orders for a specific business.<br/>
Includes revenue metrics, order counts, and customer statistics.<br/>
Results may be cached for improved performance.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/businesses/business/2001/orders/daily \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "business_id": 2001,
  "count": 3,
  "daily_orders": [
    {
      "order_date": "2025-01-01",
      "order_count": 5,
      "total_revenue": 125.75,
      "cumulative_revenue": 125.75,
      "average_order_value": 25.15,
      "unique_customers": 4
    },
    {
      "order_date": "2025-01-02",
      "order_count": 8,
      "total_revenue": 210.40,
      "cumulative_revenue": 336.15,
      "average_order_value": 26.30,
      "unique_customers": 6
    },
    {
      "order_date": "2025-01-03",
      "order_count": 6,
      "total_revenue": 180.00,
      "cumulative_revenue": 516.15,
      "average_order_value": 30.00,
      "unique_customers": 5
    }
  ]
}
```

### Response - 404 Not Found
```json
{
  "error": "Business not found"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch daily orders",
  "details": "Internal server error"
}
```

---

<a id="get-api-businesses-business-business_id-income"></a>
## GET /api/businesses/business/:business_id/income

<h2 align="center">Description</h2>
<p align="center">
Retrieves income and revenue statistics for a specific business.<br/>
Includes daily income breakdown and aggregated financial metrics.<br/>
Results may be cached to improve performance.
</p>

---

### Request (Headers + Path Params)

```bash
curl -X GET http://localhost:5000/api/businesses/business/2001/income \
  -H "Content-Type: application/json"
```

### Response - 200 OK
```json
{
  "success": true,
  "business_id": 2001,
  "income": {
    "daily_income": [
      {
        "date": "2025-01-01",
        "income": 125.75
      },
      {
        "date": "2025-01-02",
        "income": 210.40
      },
      {
        "date": "2025-01-03",
        "income": 180.00
      }
    ],
    "summary": {
      "total_income": 516.15,
      "total_orders": 19,
      "total_subtotal": 480.00,
      "total_discounts": 25.00,
      "total_tax": 38.50,
      "total_processing_fees": 12.35,
      "average_daily_income": 172.05,
      "average_order_value": 27.17,
      "days_with_orders": 3
    }
  }
}
```
### Response - 404 Not Found
```json
{
  "error": "Business not found"
}
```

### Response - 500 Internal Server Error
```json
{
  "error": "Failed to fetch income data",
  "details": "Internal server error"
}
```
---



