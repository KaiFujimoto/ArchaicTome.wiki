# Archaic Tome Routes
----------------------------

## Frontend Routes
- /login
- /signup
- /main_page - homepage
- /users/:userId - user profile
- /post/new - create post
- /comment/new - create comment 
- /post/:postId/edit - update post
- /post/:commentId/edit - update comment 

--------------------------------

## API Endpoints
--------------------------------
### users
- POST /api/users - sign up
- GET /api/userId - profile things 

### posts 
- GET /api/posts - returns relevant posts (filtered by data / params)
- GET /api/posts/:id - returns a post 
- POST /api/posts - creates a post
- PATCH /api/posts/:id - edit a post
- DELETE /api/posts/:id - remove a post

### comments 
- GET /api/comments - returns relevant comments (filtered by data / params)
- POST /api/comments - creates a comment
- PATCH /api/comments/:id - edit a comment
- DELETE /api/comments/:id - remove a comment