## users
* `POST /api/users` - sign up

## session
* `POST /api/session` - log in
* `GET /api/session` - return information about user
* `DELETE /api/session` - log out

## spots
* `GET /api/spots` - return all spots
* `GET /api/spots/current` - returns all spots of current user
* `GET /api/spots/:spotId` - returns specific spot
* `POST /api/spots` - create a new spot
* `PUT /api/spots/:spotId` - edit specific spot (if current user id === spot ownerId)
* `DELETE /api/spots/:spotId` - delete specific spot (if current user id === spot ownerId)
* `POST /api/spots/:spotId` - create an image for specific spot (if current user id === spot ownerId)

## reviews
* `GET /api/spots/:spotId/reviews` - get reviews for specific spot
* `GET /api/reviews/current` - get all reviews of current user
* `POST /api/spots/:spotId/reviews` - create review for specific spot
* `PUT /api/reviews/:reviewId` - edit specific review (if current user id === review userId)
* `DELETE /api/reviews/:reviewId` - delete specific review (if current user id === review userId)
* `POST /api/reviews/:reviewId` - create an image for specific review (if current user id === review userId)