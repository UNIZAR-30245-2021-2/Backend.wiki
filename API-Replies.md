# 🔒 Create a post
* URL: `{{HOST}}/api/v1/replies/`
* Method: `POST`
* JSON Body: 
```
{
    "user_id": 1,
    "post_id": 1,
    "body": "Respuesta de javierherrer a Primera publicación en Arquitectura del software."
}
```
* Success Response: 

```
{
    "reply": {
        "id": 1,
        "body": "Respuesta de javierherrer a Primera publicación en Arquitectura del software.",
        "user_id": 1,
        "post_id": 1,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z"
    }
}
```
# 🔒 Returns replies by post
* URL: `{{HOST}}/api/v1/replies/post/{postId}`
* Method: `GET`
* URL Params Required: `postId=[integer]`
* Success Response: 
```
{
    "replies": [
        {
            "id": 1,
            "body": "Respuesta de javierherrer a Primera publicación en Arquitectura del software.",
            "user_id": 1,
            "created_at": "2021-05-11T11:48:57.200633Z",
            "updated_at": "2021-05-11T11:48:57.200633Z"
        },
        {
            "id": 2,
            "body": "Respuesta de rubén a Primera publicación en Arquitectura del software.",
            "user_id": 4,
            "created_at": "2021-05-11T11:51:30.114898Z",
            "updated_at": "2021-05-11T11:51:30.114898Z"
        }
    ]
}
```
# 🔒 Update a stored reply by id
* URL: `{{HOST}}/api/v1/replies/{id}`
* Method: `PUT`
* URL Params Required: `id=[integer]`
* JSON Body:
```
{
    "body": "ACTUALIZADA Respuesta de javierherrer a Primera publicación en Arquitectura del software."
}
```
# 🔒 Remove a stored reply by id
* URL: `{{HOST}}/api/v1/replies/{id}`
* Method: `DELETE`
* URL Params Required: `id=[integer]`