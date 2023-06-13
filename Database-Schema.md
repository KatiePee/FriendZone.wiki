
<img width="960" alt="Screenshot 2023-06-11 at 5 17 44 PM" src="https://github.com/KatiePee/FriendZone/assets/108770352/bdb549dc-f6a9-497f-8d16-75203f4b3315">

### Backend Routes
## Users
`GET /api/users/`
* Returns the information for all users

`/api/users/:id`
* Returns the information for one user

## Session
`GET /api/auth/`
* Return the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## Listings
`GET /api/listings`
* Returns all listings

`POST /api/listings`
* Creates a listing

`PUT /api/listings/:id`
* Updates a listing

`DELETE /api/listings/:id`
* Deletes a listing

## Reviews
`GET /api/listings/:id/reviews`
* Get all reviews for a listing

`POST /api/listings/:listingId/reviews`
* Create a review for a listing

`PUT /api/reviews/:reviewId/`
* update a review for a listing

`DELETE /api/reviews/:reviewId`
* Delete a review for a listing

## Wishlist
`POST /api/listing/:listingId/wishlist`
* Create a like for an item

`DELETE /api/listing/:listingId/wishlist`
* Deletes a like for an item

## Orders
'POST /api/users/:userId/order