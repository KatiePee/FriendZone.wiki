Welcome to the FriendZone wiki!

# Backend Endpoints
## Endpoints
| Request | Purpose | Return Value 
--------- | ------- | ----------- 
GET /api/auth/ | Fetches the current logged in user or returns null | { id: int, username: STRING, email: STRING } |
POST /api/auth/login | Logs in user | { id: int, username: STRING, email: STRING } |
GET /api/auth/logout | Logsout user | {'message': 'User logged out'} |
POST /api/auth/signup | Signs up user | { id: int, username: STRING, email: STRING } |
GET /api/likes/ | get likes of a post | { user_id: INT, listing_id: INT, totalReviews: INT, avgReviews: INT, owner: user obj, images: ARRAY }
POST /api/likes/listing/:id | add like to listing | { "message": "listing added to likes" }
DELETE /api/likes/listing/:id | remove like from listing | { "message": "listing removed from likes" }
GET /api/listings | get all listings | { id: INT, name: STRING, userId: INT, price: INT, category: STRING, description: STRING, totalReviews: INT, avgRating: INT, owner: user, images: ARRAY }
