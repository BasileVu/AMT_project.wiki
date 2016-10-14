### Creating a new user
```
POST /api/users/
content-type: application/json
{
    "username": username,
    "password": password
}
```

### Get all users info
```
GET /api/users/

Returns the info of all the users as json.
```

### Get info of a given user
```
GET /api/users/{username}

Returns the info of the user.
```

### Delete a given user
```
DELETE /api/users/{username}
```