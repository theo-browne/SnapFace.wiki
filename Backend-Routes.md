## API Endpoints

### Users
* `GET /api/users`- returns users list for search feature (list be sorted)
* `POST /api/users` - creates a new user
* `GET /api/users/:id` - returns information for a user's profile (name, profile photo, posts)

### Session
* `POST /api/session` - login
* `DELETE /api/session` -  logout 

### Posts
* `GET /api/posts` - returns posts for news feed
* `POST/api/posts` - creates a new post 
* `DELETE/api/posts` - deletes a post
* `UPDATE/api/posts` - updates a post
* `GET /api/posts/:id` - gets detailed information on post (all comments)

### Comments
* `POST/api/comments` - creates a new comment 
* `DELETE/api/comments` - deletes a comment
* `UPDATE/api/comments` - updates a comment

### Reactions
* `POST /api/reactions` - creates a reaction
* `DELETE /api/reactions` - deletes a reaction

### Friends
* `POST /api/friends` - creates a friendship
* `DELETE /api/friends` - deletes a friendship


