Latest version : 1.0  
Last modified : 10/06/2021

# App
## App status 
`GET` `/`  
Get the current app status. Will return a `404` error if server is down.

**Headers**  
`None`

**Params**  
`None`

**Response**  
```js
{
    "version": "1.0", // The current API version.
    "status": "live" // The current app status. Only 'live' is currently used.
}
```

# Authentication
## Signin
`POST` `/v1/signin`  
Get a API access token for the user.

**Headers**  
`None`

**Params**  
* `identifier` - The Enedis customer id or email of the user.
* `password` - The password of the user

**Response**  
```js
{
    "token": "lYfGe3QiDZZR30xxsxBfqRC0DsMnDhBX" // The access token of the user
}
```