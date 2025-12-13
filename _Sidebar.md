## API Documentation

- [Overview](API-Overview)

## Authentication
- [[Signup|Authentication#post-api-auth-signup]]
- [[Login|Authentication#post-api-auth-login]]

## User
- [[User Details|User#get-api-auth-users-user_id]]
- [[User Request|User#post-api-users-user_id-request]]

## Businesses
- [[Save Businesses|Businesses#post-api-businesses-save-from-places]]
- [[All Businesses|Businesses#get-api-businesses-get-all]]
- [[Business By ID|Businesses#get-api-businesses-business_id]]
- [[Business Items|Businesses#get-api-businesses-business_id-items]]
- [[Items Popular|Businesses#get-api-businesses-business-business_id-items-popular]]
- [[Orders Daily|Businesses#get-api-businesses-business-business_id-orders-daily]]
- [[Business Income|Businesses#get-api-businesses-business-business_id-income]]

## Items
- [[Get Items|Items#get-api-items]]
- [[Create Item|Items#post-api-business-business_id-items]]
- [[Update Item|Items#put-api-business-business_id-items-item_id]]
- [[Delete Item|Items#delete-api-business-business_id-items-item_id]]

## Orders
- [[Create Order|Orders#post-api-orders-create]]
- [[Order By ID|Orders#get-api-orders-order_id]]
- [[User Orders|Orders#get-api-orders-user-user_id]]
- [[Business Orders|Orders#get-api-orders-business-business_id]]
- [[Update Status|Orders#put-api-orders-order_id-status]]
- [[QR Code|Orders#gget-api-orders-order_id-qr-code]]

## Promotions
- [[Create Promo|Promos#post-api-promo-create]]
- [[Promo Types|Promos#get-api-promo-types]]
- [[Business Promos|Promos#get-api-promo-business-business_id]]
- [[Promo Usage|Promos#get-api-promo-promo_id-business-business_id-usage]]
- [[Promo Usage All|Promos#get-api-promo-business-business_id-promos-usage]]
- [[Validate Promo|Promos#post-api-promo-validate]]
- [[User Savings|Promos#post-api-promo-validate]]

## Google Places
- [[Nearby Search|Places#post-api-places-nearby-search]]

## Charts

- [[Charts|Charts#charts]]

## User Stories

- [[Stories|User-Stories#user-stories]]
