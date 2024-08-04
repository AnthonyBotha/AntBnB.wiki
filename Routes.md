# User
* /api/users/ 'post' creates a new user
* /api/users/:id 'get' returns User with that id

# Session
* /api/session/ 'get' Logs in a User
* /api/session. 'delete' Logs out a User

# Spots
* /api/spots/ 'get' returns all spots
* /api/spots/current 'get' returns all the spots that the current User owns
* /api/spots/ 'post' creates a new spot
* /api/spots/:spotId 'get' returns the details for a spot
* /api/spots/:spotId 'put' updates a spot
* /api/spots/:spotId 'delete' deletes a spot

# Spot Images
* /api/spots/:spotId/images 'post' creates or adds a new spot image
* /api/spot-images/:imageId 'delete' deletes a spot image

# Reviews
* /api/spots/:spotId/reviews 'get' lists all the reviews for a spot
* /api/reviews/current 'get' lists the all the reviews of the current User
* /api/spots/:spotId/reviews 'post' creates a new review for a spot
* /api/reviews/:reviewId 'put' updates a review
* /api/reviews/:reviewId 'delete' delete a review






