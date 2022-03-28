# API - made with fastapi
## Login
Für den Benutzer Login wird ein Passwort und ein Benutzername benötigt.
Sobald diese eingegeben werden wir ein JSON Web Token generiert, der nun unser 'Acces Token' ist. Er ist für den Login 30 Minuten gültig.
Der Login wird mit dem API-Call `/token` durchgeführt. 

Security Schema: ` OAuth2`

### /token Call `POST`
Bei einem erfolgreichen Response wird folgendes zurückgegeben:

`{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJqdyIsImV4cCI6MTY0ODQ5MzQzOX0.ZjZzCVeO00YrW_SIitCL0WFm2L9CRwjKMy20tJBNgO0",
  "token_type": "bearer"
}`

### `/users Calls`
Für die /user-Calls  muss man nicht bei allen Calls authentifiziert sein.

#### `/users/me` 
`GET`
Gibt den aktuellen Benutzernamen und seine E-Mail-Adresse zurück.
Für diesen Call muss man authentifiziert sein.

Response Body:
```
{
  "userName": "string",
  "email": "string"
}
```

#### `/users/create`
`POST`
Kreiert einen Benutzer in der Datenbank.

Request Body:

```
{
  "userName": "string",
  "email": "string",
  "password": "string"
}
```

#### `/users/all`
`GET`Gibt alle Benutzer in der Datenbank zurück.

Response Body:

```
[
  {
    "email": "example@example.com",
    "userID": 1,
    "coins": 10.5,
    "userName": "exampleuser",
    "password": "nicehash"
  }
]
```

#### /users/{user_id}
`GET` Anhand der Benutzer-ID wird der Benutzer mit zusätzlichen Attributen zurückgegeben.

Response Body:
```
{
  "userName": "string",
  "email": "string",
  "userID": 0,
  "coins": 0
}
```


### `/history Calls`

#### `/history/me`
`GET`
#### `/history/create`
`POST`
#### `/history/delete`
`POST`

### `/coordinates Calls`

#### `/coordinates/create`
`POST`

#### `/coordinates/delete`
`POST`

#### `/coordinates/calculateDistance`
`POST`








