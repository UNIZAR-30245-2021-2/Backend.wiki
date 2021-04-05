# Create a new user
* URL: `{{HOST}}/api/v1/users/`
* Method: `POST`
* JSON Body: 
```
{
    "username": "salome", 
    "email": "salome@unizar.es", 
    "year": 3,
    "admin": true,
    "password": "123456"
}
```
* Success Response: 

```
{
    "user": {
        "id": 5,
        "username": "salome",
        "email": "salome@unizar.es",
        "picture": "https://placekitten.com/g/300/300",
        "year": 3,
        "admin": true,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z"
    }
}
```
# Login
* URL: `{{HOST}}/api/v1/users/login/`
* Method: `POST`
* JSON Body: 
```
{
    "username": "salome",
    "password": "123456"
}
```
* Success Response: 

```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NX0.SXyK8vjqOC1wBq_ItwBCP6pgB5jEZFf4xg_LAh3E5MM",
    "user": {
        "id": 5,
        "username": "salome",
        "email": "salome@unizar.es",
        "picture": "https://placekitten.com/g/300/300",
        "year": 3,
        "admin": true,
        "created_at": "2021-04-05T15:34:59.615278Z",
        "updated_at": "2021-04-05T15:34:59.615278Z"
    }
}
```
* Error response:
```
{
    "message": "sql: no rows in result set"
}
```
```
{
    "message": "password don't match"
}
```
# 🔒 Response one user by username
* URL: `{{HOST}}/api/v1/users/{id}`
* Method: `GET`
* URL Params Required: `id=[integer]`
* Success Response: 
```
{
    "user": {
        "id": 5,
        "username": "salome",
        "email": "salome@unizar.es",
        "picture": "https://placekitten.com/g/300/300",
        "year": 3,
        "admin": true,
        "created_at": "2021-04-05T15:34:59.615278Z",
        "updated_at": "2021-04-05T15:34:59.615278Z"
    }
}
```
* Error response:
```
{
    "message": "sql: no rows in result set"
}
```
# 🔒 Update a stored user by id
* URL: `{{HOST}}/api/v1/users/{id}`
* Method: `PUT`
* URL Params Required: `id=[integer]`
* JSON Body:
```
{
    "email": "salome@unizar.es",
    "picture": "https://placekitten.com/g/300/300",
    "year": 2
}
```
# 🔒 Remove a stored user by id
* URL: `{{HOST}}/api/v1/users/{id}`
* Method: `DELETE`
* URL Params Required: `id=[integer]`