# Database Schema
### users

### posts
`user_id` references `users.id`
### reviews
`user_id` references `users.id`
`post_id` references `posts.id`
### watchlist
`user_id` references `users.id`
`post_id` references `posts_id`
### playlist
`user_id` references `users.id`
`post_id` references `posts_id`

![](https://cdn.discordapp.com/attachments/1067973125603590234/1118031809704362004/image.png)

