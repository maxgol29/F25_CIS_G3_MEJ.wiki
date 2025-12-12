| Area          | Method | Endpoint                                              | Description                                                        |
| ------------- | ------ | ----------------------------------------------------- | ------------------------------------------------------------------ |
| Health        | GET    | `/api/health`                                         | API healthcheck                                                    |
| Auth          | POST   | `/api/auth/signup`                                    | Register a new user (customer or owner)                            |
| Auth          | POST   | `/api/auth/login`                                     | Login and return JWT tokens                                        |
| User          | GET    | `/api/auth/users/:user_id`                            | Get user details (JWT required)                                    |
| User          | POST   | `/api/users/:user_id/request`                         | User requests address change                                       |
| Items         | GET    | `/api/items`                                          | Get items (filters: limit, business_id, google_place_id, category) |
| Items         | POST   | `/api/business/:business_id/items`                    | Create item for business                                           |
| Items         | PUT    | `/api/business/:business_id/items/:item_id`           | Update item                                                        |
| Items         | DELETE | `/api/business/:business_id/items/:item_id`           | Delete item                                                        |
| Items         | GET    | `/api/business/:business_id/items/popular`            | Get popular items                                                  |
| Businesses    | POST   | `/api/businesses/save-from-places`                    | Save Google Places search results                                  |
| Businesses    | GET    | `/api/businesses/get-all`                             | Get all businesses (optional limit)                                |
| Businesses    | GET    | `/api/businesses/:business_id`                        | Get specific business                                              |
| Businesses    | GET    | `/api/businesses/:business_id/items`                  | Get business items                                                 |
| Businesses    | GET    | `/api/businesses/business/:business_id/items/popular` | Popular items by business                                          |
| Businesses    | GET    | `/api/businesses/business/:business_id/orders/daily`  | Get daily orders summary                                           |
| Businesses    | GET    | `/api/businesses/business/:business_id/income`        | Get income statistics                                              |
| Orders        | POST   | `/api/orders/create`                                  | Create new order                                                   |
| Orders        | GET    | `/api/orders/:order_id`                               | Get order by ID                                                    |
| Orders        | GET    | `/api/orders/user/:user_id`                           | Get order history for user                                         |
| Orders        | GET    | `/api/orders/business/:business_id`                   | Get orders for business                                            |
| Orders        | PUT    | `/api/orders/:order_id/status`                        | Update order status                                                |
| Orders        | GET    | `/api/orders/:order_id/qr-code`                       | Generate QR code for order                                         |
| Promos        | POST   | `/api/promo/create`                                   | Create promo code                                                  |
| Promos        | GET    | `/api/promo/types`                                    | List promo code types                                              |
| Promos        | GET    | `/api/promo/business/:business_id`                    | Get business promos                                                |
| Promos        | GET    | `/api/promo/:promo_id/business/:business_id/usage`    | Promo usage history                                                |
| Promos        | GET    | `/api/promo/business/:business_id/promos/usage`       | Usage history of all promos                                        |
| Promos        | POST   | `/api/promo/validate`                                 | Validate promo and calculate discount                              |
| Promos        | GET    | `/api/promo/users/:user_id/savings`                   | Total savings for user                                             |
| Google Places | POST   | `/api/places/nearby-search`                           | Nearby businesses via Places API                                  |