# API Documentation
Base URL: https://supreme-system-jjrxpxjw4p793qxvw-8001.app.github.dev/api/

## Authentication
### Register: Create a new user account.

URL: POST /register

Parameters: name, email, password

Response: User details with authentication token.

### Login: Authenticate a user and return a token.

URL: POST /login

Parameters: email, password

Response: User details with authentication token.

### Logout: Revoke the user's token.

URL: POST /logout

Middleware: auth:sanctum

Response: Success message.

### Social Login Redirect: Redirect to social login provider.

URL: GET /login/{provider}

Parameters: provider (e.g., google, facebook)

Response: Redirect to provider.

### User Profile

Get Profile: Retrieve a user's profile information.

URL: GET /profile/{id?}

Parameters: id (optional)

Response: User profile details.

### Update Profile: Update a user's profile information.

URL: PUT /profile/{id}

Parameters: name, email, bio, etc.

Response: Updated user profile details.

## Posts
### Get All Posts: Retrieve all posts by a user.

URL: GET /posts/{uid?}

Parameters: uid (optional)

Response: List of posts.

### Get Post by ID: Retrieve a single post by its ID.

URL: GET /post/{id?}

Parameters: id (optional)

Response: Post details.

### Create Post: Create a new post.

URL: POST /posts/create

Middleware: auth:sanctum

Parameters: title, content, etc.

Response: Created post details.

### Update Post: Update an existing post.

URL: PUT /posts/update/{id}

Middleware: auth:sanctum

Parameters: title, content, etc.

Response: Updated post details.

### Delete Post: Delete a post.

URL: POST /posts/delete/{id}

Middleware: auth:sanctum

Response: Success message.

## Friend Requests and Friends

### Send Friend Request: Send a friend request to a user.

URL: POST /friend-request/{uid}

Middleware: auth:sanctum

Response: Success message.

### Respond to Friend Request: Accept or decline a friend request.

URL: PUT /friend-request/respond/{id}

Middleware: auth:sanctum

Parameters: status (accepted/declined)

Response: Success message.

### Get Friend Requests: Retrieve friend requests for a user.

URL: GET /friend-requests/{uid}

Middleware: auth:sanctum

Response: List of friend requests.

### Get My Friend Requests: Retrieve the authenticated user's friend requests.

URL: GET /friend-requests

Middleware: auth:sanctum

Response: List of friend requests.

### Get User's Friend Requests: Retrieve friend requests for a specific user.

URL: GET /{uid}/friend-requests

Middleware: auth:sanctum

Response: List of friend requests.

### Get Friends: Retrieve the authenticated user's friends list.

URL: GET /friends

Middleware: auth:sanctum

Response: List of friends.

### Search Users: Search for users.

URL: GET /search-users

Middleware: auth:sanctum

Response: List of users.

### Search Friends: Search for friends.

URL: GET /search-friends/{userId}

Middleware: auth:sanctum

Response: List of friends.

## Groups
### Create Group: Create a new group.

URL: POST /groups
Middleware: auth:sanctum
Parameters: name, description, etc.
Response: Created group details.
### Add User to Group: Add a user to a group.

URL: POST /groups/{groupId}/add-user
Middleware: auth:sanctum
Parameters: userId
Response: Success message.
### Get Groups: Retrieve all groups.

URL: GET /groups
Middleware: auth:sanctum

Response: List of groups.

### Get My Groups: Retrieve groups the authenticated user is a member of.

URL: GET /mygroups

Middleware: auth:sanctum

Response: List of groups.

### Get Group Users: Retrieve users in a group.

URL: GET /groupusers/{groupId}

Middleware: auth:sanctum

Response: List of group members.

## Tasks
### Get Tasks: Retrieve all tasks.

URL: GET /tasks

Middleware: auth:sanctum

Response: List of tasks.

### Create Task: Create a new task.

URL: POST /tasks/create

Middleware: auth:sanctum

Parameters: title, description, due_date, etc.

Response: Created task details.

### Update Task: Update an existing task.

URL: PUT /tasks/update/{taskId}

Middleware: auth:sanctum

Parameters: title, description, due_date, etc.

Response: Updated task details.

### Delete Task: Delete a task.

URL: POST /tasks/delete/{taskId}

Middleware: auth:sanctum

Response: Success message.