<a id="post-api-places-nearby-search"></a>
## POST /api/places/nearby-search

<h2 align="center">Description</h2>
<p align="center">
Searches for nearby businesses using the Google Places API.<br/>
Results are filtered by location, radius, and business type.<br/>
Top-rated nearby places are returned with detailed information.
</p>

---

### Request (Headers + Body)

```bash
curl -X POST http://localhost:5000/api/places/nearby-search \
  -H "Content-Type: application/json" \
  -d '{
    "latitude": 29.4241,
    "longitude": -98.4936,
    "radius": 3200,
    "type": "restaurant"
  }'
```

### Response - 200 OK
```json
{
  "success": true,
  "places": [
    {
      "google_place_id": "ChIJN1t_tDeuEmsRUsoyG83frY4",
      "name": "Test Coffee Shop",
      "rating": 4.6,
      "total_reviews": 128,
      "address": "123 Market St, San Antonio, TX",
      "latitude": 29.4245,
      "longitude": -98.4932,
      "phone": "+1201234567",
      "website": "https://testcoffeeshop.com",
      "types": ["cafe", "restaurant"]
    },
    {
      "google_place_id": "ChIJrTLr-GyuEmsRBfy61i59si0",
      "name": "Test Burger Place",
      "rating": 4.4,
      "total_reviews": 215,
      "address": "456 Main St, San Antonio, TX",
      "latitude": 29.4251,
      "longitude": -98.4951,
      "phone": "+1201234567",
      "website": "https://testburgerplace.com",
      "types": ["restaurant", "food"]
    }
  ]
}
```

### Response - 400 Bad Request
```json
{
  "error": "Missing latitude or longitude",
  "received": {
    "radius": 3200,
    "type": "restaurant"
  }
}
```
### Response - 500 Internal Server Error
```json
{
  "error": "API error"
}
```
