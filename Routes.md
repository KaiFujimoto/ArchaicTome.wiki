# Archaic Tome Routes
----------------------------

## Frontend Routes
- /login or sign up page
- /feed - homepage
- /users/:userId - user profile
- /users/:userId/about - user profile info
- /users/:userId/friends - user friends
- /post/id - post show
--------------------------------

## API Endpoints
--------------------------------
### users
- GET /api/users/userId - returns user profile
- POST /api/users - signup new user
- PATCH /api/users/:id - edit profile information 

## friendships
- GET /api/friendships - return current user friend requests
- POST /api/users/:id/add_friend#request_friendship - add a new friend request
- PATCH /api/users/:id/accept_request#accept_friendship - accept friend request
- DELETE /api/users/:id/reject_request#reject_friendship - delete friend request

## sessions
- POST /api/session -login user and start session
- DELETE /api/session -logout user and end session

### posts/ feed 
- GET /api/posts - returns relevant posts (filtered by data / params)
- POST /api/posts - creates a post
- PATCH /api/posts/:id - edit a post
- DELETE /api/posts/:id - remove a post

### comments 
- POST /api/comments - creates a comment
- PATCH /api/comments/:id - edit a comment
- DELETE /api/comments/:id - remove a comment