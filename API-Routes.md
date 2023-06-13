This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### Posts
A logged in user may view all posts.

`GET /api/posts`

A logged in user may view a posts full content.

`GET /api/posts/:id`

A logged in user may view their posts.

`GET /api/user/:id/posts`

A logged in user may post/update or delete a post without causing a redirect.

`POST /api/users/:id/posts`
`PUT /api/users/:id`
`DELETE /api/users/:id`

### Reviews

A logged in user may view all reviews

`GET /api/reviews`

A logged in user may view all their reviews

`GET /api/user/:id/reviews`

A logged in user may post/update or delete a review without causing a redirect.

`POST /api/user/:id/review`
`PUT /api/reviews/:id`
`DELETE /api/reviews/:id`