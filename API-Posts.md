# 🔒 Create a post
* URL: `{{HOST}}/api/v1/posts/`
* Method: `POST`
* JSON Body: 
```
{
    "title": "Anuncio SisInfo",
    "category": "Anuncio",
    "body": "Cuerpo de la publicación",
    "user_id": 4,
    "subject_id": 3
}
```
* Success Response: 

```
{
    "post": {
        "id": 3,
        "title": "Anuncio SisInfo",
        "category": "Anuncio",
        "body": "Cuerpo de la publicación",
        "user_id": 4,
        "subject_id": 3,
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z"
    }
}
```
# 🔒 Returns post by id
* URL: `{{HOST}}/api/v1/posts/{id}`
* Method: `GET`
* URL Params Required: `id=[integer]`
* Success Response: 
```
{
    "post": {
        "id": 1,
        "title": "Primera publicación",
        "category": "Anuncio",
        "body": "Anuncio vinculado a la asignatura de Arquitectura del software.",
        "user_id": 1,
        "subject_id": 1,
        "created_at": "2021-03-08T16:13:06.63227Z",
        "updated_at": "2021-03-08T16:13:06.63227Z"
    }
}
```
# 🔒 Returns ordered posts by subject
* URL: `{{HOST}}/api/v1/posts/subject/{subjectId}/{order}`
* Method: `GET`
* URL Params Required: `subjectId=[integer]` `order=[created/updated]`
* Success Response: 
```
{
    "posts": [
        {
            "id": 1,
            "title": "Primera publicación",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:06.63227Z",
            "updated_at": "2021-03-08T16:13:06.63227Z"
        },
        {
            "id": 4,
            "title": "Primera publicación COPIA",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:06.63227Z",
            "updated_at": "2021-03-08T16:13:06.63227Z"
        },
        {
            "id": 2,
            "title": "Segunda publicación",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:33.821175Z",
            "updated_at": "2021-03-08T16:13:33.821175Z"
        }
    ]
}
```
# 🔒 Returns posts by subject and category
* URL: `{{HOST}}/api/v1/posts/{subjectId}/category/{category}`
* Method: `GET`
* URL Params Required: `subjectId=[integer]` `category=[string]`
* Success Response: 
```
{
    "posts": [
        {
            "id": 1,
            "title": "Primera publicación",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:06.63227Z",
            "updated_at": "2021-03-08T16:13:06.63227Z"
        },
        {
            "id": 2,
            "title": "Segunda publicación",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:33.821175Z",
            "updated_at": "2021-03-08T16:13:33.821175Z"
        },
        {
            "id": 4,
            "title": "Primera publicación COPIA",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:06.63227Z",
            "updated_at": "2021-03-08T16:13:06.63227Z"
        }
    ]
}
```
# 🔒 Returns posts by subject and title
* URL: `{{HOST}}/api/v1/posts/{subjectId}/title/{title}`
* Method: `GET`
* URL Params Required: `subjectId=[integer]` `title=[string]`
* Success Response: 
```
{
    "posts": [
        {
            "id": 1,
            "title": "Primera publicación",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:06.63227Z",
            "updated_at": "2021-03-08T16:13:06.63227Z"
        },
        {
            "id": 4,
            "title": "Primera publicación COPIA",
            "category": "Anuncio",
            "created_at": "2021-03-08T16:13:06.63227Z",
            "updated_at": "2021-03-08T16:13:06.63227Z"
        }
    ]
}
```
# 🔒 Update a stored post by id
* URL: `{{HOST}}/api/v1/posts/{id}`
* Method: `PUT`
* URL Params Required: `id=[integer]`
* JSON Body:
```
{
    "title": "Anuncio SisInfo",
    "category": "Duda",
    "body": "Cuerpo de la publicación"
}
```
# 🔒 Remove a stored post by id
* URL: `{{HOST}}/api/v1/posts/{id}`
* Method: `DELETE`
* URL Params Required: `id=[integer]`