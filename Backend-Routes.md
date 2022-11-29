## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the information of a particular user and their reviews on businesses
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `businesses`
+ `GET /api/businesses` - returns relevant businesses (filtered by search query/category/location)
+ `GET /api/businesses/:id` - returns the information of a particular business and their reviews by users

### `reviews`
+ `GET /api/businesses/:id/reviews` - returns all the reviews on a business
+ `GET /api/reviews/:id` - returns a particular review on a business
+ `POST /api/businesses/:id/reviews` - create a review on a business
+ `PATCH /api/reviews/:id` - update a particular review
+ `DELETE /api/reviews/:id` - delete a particular review