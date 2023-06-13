# Database Schema
### users

### posts
`user_id` references `users.id`
### post_images
`post_id` references `posts.id`
### reviews
`user_id` references `users.id`
`post_id` references `posts.id`
### watchlist
`user_id` references `users.id`
`post_id` references `posts_id`
### playlist
`user_id` references `users.id`
`post_id` references `posts_id`

![image](https://github.com/raoulandalis/Flix/assets/120342156/3f167346-b9c0-4c13-907c-119eec217abe)
