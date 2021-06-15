Latest version : 1.0  
Last modified : 11/06/2021

* [Bad requests](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#bad-requests)
* [App](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#app)
    * [App status](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#app-status)
* [Authentication](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#authentication)
    * [Enedis authorization URL](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#enedis-authorization-url)
    * [Signin](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#signin)

# Bad requests
All bad requests will return a `400` error with one of these formats :  
```js
{
    "statusCode": 400,
    "message": "Un message d'erreur", // An error message OR a list of error messages
    "error": "Bad Request"
}
```
```js
{
    "statusCode": 400,
    "message": ["Un message d'erreur", "Un autre message d'erreur"], // An error message OR a list of error messages
    "error": "Bad Request"
}
```

# App
## App status 
`GET` `/`  
Get the current app status.

**Headers**  
`None`

**Params**  
`None`

**Response**  
`200` `Success`
```js
{
    "version": "1.0", // The current API version.
    "status": "live" // The current app status. Only 'live' is currently used.
}
```

# Authentication
## Enedis authorization URL
`POST` `/v1/auth/enedis-authorization-url`  
Get the URL for Enedis customer authentication.

**Headers**  
`None`

**Params**  
`None`

**Response**  
`200` `Success`
```js
{
    "url": "https://example.com" // The URL where to redirect the user for authentication
}
```

## Signin
`POST` `/v1/auth/signin`  
Get a API access token for the user.

**Headers**  
`None`

**Params**  
* `identifier` - The Enedis customer id or email of the user.
* `password` - The password of the user

**Response**  
`200` `Success`
```js
{
    "token": "lYfGe3QiDZZR30xxsxBfqRC0DsMnDhBX" // The access token of the user
}
```
`401` `Signin failed`
```
{
    "statusCode": 401,
    "message": "Mot de passe ou identifiant invalide"
}
```