## API Documentation

- [Overview](API-Overview)

## Authentication
- [[Signup|Authentication#post-api-auth-signup]]
- [[Login|Authentication#post-api-auth-login]]

## User
- [[User Details|User#get-api-auth-users-user_id]]
- [[User Request|User#post-api-users-user_id-request]]



## Businesses
- [Get All Businesses](Businesses#get-apibusinessesget-all)
- [Get Business By ID](Businesses#get-apibusinessesbusiness_id)
- [Business Items](Businesses#get-apibusinessesbusinessbusiness_iditems)
- [Business Income](Businesses#get-apibusinessesbusinessbusiness_idincome)

## Items
- [Get Items](Items#get-api-items)
- [Create Item](Items#post-apibusinessbusiness_iditems)
- [Update Item](Items#put-apibusinessbusiness_iditemsitem_id)
- [Delete Item](Items#delete-apibusinessbusiness_iditemsitem_id)
- [Popular Items](Items#get-apibusinessbusiness_iditemspopular)

## Orders
- [Create Order](Orders#post-apiorderscreate)
- [Order By ID](Orders#get-apiordersorder_id)
- [User Orders](Orders#get-apiordersuseruser_id)
- [Business Orders](Orders#get-apiordersbusinessbusiness_id)
- [Update Status](Orders#put-apiordersorder_idstatus)
- [QR Code](Orders#get-apiordersorder_idqr-code)

## Promotions
- [Create Promo](Promos#post-apipromocreate)
- [Promo Types](Promos#get-apipromotypes)
- [Business Promos](Promos#get-apipromobusinessbusiness_id)
- [Promo Usage](Promos#get-apipromopromo_idbusinessbusiness_idusage)
- [Validate Promo](Promos#post-apipromovalidate)
- [User Savings](Promos#get-apipromousersuser_idsavings)

## Google Places
- [Nearby Search](Places#post-apiplacesnearby-search)
