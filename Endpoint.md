# Endpoint
## Endpoint List
### Link Minio
* _**GET**_ `localhost:8080/storage/check`
### Buckets list
* _**GET**_ `localhost:8080/list/buckets`
### Bucket object list
* _**GET**_ `localhost:8080/list/:bucket`

## Endpoint Download
### Download object
_**GET**_ `localhost:8080/storage/download/:bucket/:object`

## Endpoint Create File PDF
### Create file
_**POST**_ `localhost:8080/create`

**Request body json**
```JSON
{
    "file_pdf": 1,
    "file_img": "lim.png",
    "name": "Bryan Carlos Galvao",
    "cpf": "159.733.062-08",
    "rg": "37.372.677-6",
    "birth_date": "19/04/1951",
    "code_postal": "64217-310",
    "address": "Rua Manoel Paulino Marques",
    "number": "706",
    "district": "Sao Vicente de Paula",
    "city": "Parnaiba",
    "state": "PI",
    "email": "bryan.carlos.galvao@ramiresmotors.com.br",
    "cell": "(86) 98947-5052",
    "telephone": "(86) 3603-8230"
}
```

**Response**

**object**