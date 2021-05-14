# 🔒 Create a subject
* URL: `{{HOST}}/api/v1/subjects/`
* Method: `POST`
* JSON Body: 
```
{
    "name": "Sistemas Distribuidos",
    "year": 3
}
```
* Success Response: 

```
{
    "post": {
        "id": 7,
        "name": "Sistemas Distribuidos",
        "year": 3
    }
}
```
# 🔒 Returns subjects by year
* URL: `{{HOST}}/api/v1/subjects/subject/{year}`
* Method: `GET`
* URL Params Required: `year=[integer]`
* Success Response: 
```
{
    "posts": [
        {
            "id": 1,
            "name": "Arquitectura software",
            "year": 3
        },
        {
            "id": 3,
            "name": "Sistemas de Información",
            "year": 3
        },
        {
            "id": 7,
            "name": "Sistemas Distribuidos",
            "year": 3
        }
    ]
}
```
# 🔒 Remove a stored subject by id
* URL: `{{HOST}}/api/v1/subjects/{id}`
* Method: `DELETE`
* URL Params Required: `id=[integer]`