# Session
- /me
    - GET:  Returns current user's information
    - PUT: Updates a user's information
    - DELETE: Deletes current user from database
- /login
    - POST: Logs in user with valid credentials and returns user information
- /signup
    -POST: Creates new user, logs user in, and returns newly created user information
- /logout
    - DELETE: Removes current user information and returns null

# Users
- /users
    - GET: Get all users
- /users/:userId
    - GET: Get one user by ID
    - PUT: Update one user

# WorkSpaces
- /workspaces
    - GET: Get all workspaces
    - POST: Create new workspace and return the workspace information
- /workspaces/:workspaceId
    - GET: Get one workspace
    - PUT: Update one workspace
    - DELETE: 
        - if owned: Deletes workspace
        - if joined: removes user from workspace
# Channels
- /channels
    - GET: Get all channels
    - POST: Create new channel
- /channels/:channelId
    - GET: Get one channel
    - PUT: Update channel
    - Delete: Delete a channel
# Messages
- /messages
    - GET: Get all messages
    - POST: Create message
- /messages/:messageId
    - GET: Get a message
    - PUT: Update a message 
    - DELETE: Deletes a message
# Comments
- /comments
    - GET: Get all comments
    - POST: Create comment
- /comments/:commentId
    - GET: Get a comment
    - PUT: Update a comment 
    - DELETE: Deletes a comment
