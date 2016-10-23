This is the REST API used by an admin to alter the users.

The collection of requests to test the API and its usage can be found on the [postman script page](https://github.com/BenjaminSchubert/AMT_project/wiki/Postman-script).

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

### Update info of a given user
Only the fields specified in the Json are updated. In the following example, it will be the password and quote.
```
PATCH /api/users/{username}
content-type: application/json
{
    "password": password,
    "quote": quote
}
```

### Delete a given user
```
DELETE /api/users/{username}
```