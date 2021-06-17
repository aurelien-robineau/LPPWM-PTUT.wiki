Latest version : 1.0  
Last modified : 15/06/2021

* [Bad requests](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#bad-requests)
* [App](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#app)
    * [App status](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#app-status)
* [Authentication](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#authentication)
    * [Enedis authorization URL](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#enedis-authorization-url)
    * [Signin](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#signin)
    * [Signup](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#signup)
* [Users](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#users)
    * [Fresh token](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#fresh-token)
* [User consumption](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#user-consumption)
    * [User consumption of a day](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#user-consumption-of-a-day)
    * [User consumption of a week](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#user-consumption-of-a-week)
    * [User consumption of a month](https://github.com/aurelien-robineau/LPPWM-PTUT/wiki/API-Documentation#user-consumption-of-a-month)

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
Authentication is based on Json Web Tokens (JWT). An access JWT grant allows to check the user identity on the server.  
Access JWTs have a lifetime of 1 hour. When an access JWT expires, a new one can be fetch with a refresh JWT.  
A refresh JWT can be used only once and expires after one year.  
Access JWTs must be passed as the `Authorization` header of the request.

## Enedis authorization URL
`POST` `/v1/auth/enedis-authorization-url`  
Get the URL for Enedis customer authentication.  
When the user successfully consent to the usage of its data from this URL, he will be redirected to a URL on the front-end off our app with parameters. Get the `code` parameter to signup on the app.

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
Get an API access token and refresh token for the user.

**Headers**  
`None`

**Params**  
* `identifier` - The Enedis customer id or email of the user.
* `password` - The password of the user.

**Response**  
`200` `Success`
```js
{
    "token": "lYfGe3QiDZZR30xxsxBfqRC0DsMnDhBX", // The access token of the user
    "refreshToken": "cUBOxV2DAh5ravgrxTm3QElz3KtBNi9s" // The refresh token of the user
}
```
`401` `Signin failed`
```js
{
    "statusCode": 401,
    "message": "Mot de passe ou identifiant invalide"
}
```

## Signup
`POST` `/v1/auth/signup`  
Create a new user from an Enedis authoziration code and return an API access token and refresh token.

**Headers**  
`None`

**Params**  
* `code` - The Enedis authorization code provided by Enedis after the user's consent.
* `password` - The password the user wants to use for his account.

**Response**  
`200` `Success`
```js
{
    "token": "lYfGe3QiDZZR30xxsxBfqRC0DsMnDhBX", // The access token of the user
    "refreshToken": "cUBOxV2DAh5ravgrxTm3QElz3KtBNi9s" // The refresh token of the user
}
```
`400` `Wrong authorization code`
```js
{
    "statusCode": 400,
    "message": "Le code d'autorisation Enedis n'existe pas, a expiré ou a déjà été utilisé"
}
```

# Users
## Fresh token
`POST` `/v1/users/token`  
Get a new API access token and refresh token for the user.

**Headers**  
`None`

**Params**  
* `refreshToken` - The user's refresh token.

**Response**  
`200` `Success`
```js
{
    "token": "lYfGe3QiDZZR30xxsxBfqRC0DsMnDhBX", // A new access token for the user
    "refreshToken": "cUBOxV2DAh5ravgrxTm3QElz3KtBNi9s" // A new refresh token for the user
}
```
`400` `Wrong refresh token`
```js
{
    "statusCode": 400,
    "message": "Le jeton de rafraîchissement est invalide"
}
```
# User consumption
## User consumption of a day
`POST` `/v1/user-consumptions/day`  
Get the user's consumption for a specific day.

**Headers**  
* `Authorization` : `Bearer <userToken>`

**Params**  
* `usagePointId` - The id of the usage point to load the consumption from.
* `date` - The date of the day to load the consumption for. Must be in ISO format.

**Response**  
`200` `Success`
```js
{
    usagePointId: 12345678912345, // The usage point id of the consumption
    days: [ // All the days loaded (always one for the 'DAY' data range)
        {
            "id": 25
            "valueWatt": 12658, // The total consumption for this day
            "date": "2021-04-29" // The date of the day
        }
    ],
    totalValueWatt: 12658, // The total consumption for this day
    date: "2021-04-29", // The date of the day
    type: "DAY" // The data range
}
```
`400` `Wrong date`
```js
{
    "statusCode": 400,
    "message": "Pas de données disponibles pour la période demandée"
}
```

## User consumption of a week
`POST` `/v1/user-consumptions/week`  
Get the user's consumption for a specific week.

**Headers**  
* `Authorization` : `Bearer <userToken>`

**Params**  
* `usagePointId` - The id of the usage point to load the consumption from.
* `date` - A date of the week to load the consumption for. Must be in ISO format.

**Response**  
`200` `Success`
```js
{
    usagePointId: 12345678912345, // The usage point id of the consumption
    days: [ // All the days of the week data
        {
            "id": 25
            "valueWatt": 12658, // The total consumption for this day
            "date": "2021-04-07" // The date of the day
        },
        {
            "id": 26
            "valueWatt": 26478, // The total consumption for this day
            "date": "2021-04-08" // The date of the day
        }
        // ...
    ],
    totalValueWatt: 103521, // The total consumption for this week
    date: "2021-04-13", // The last date of the week loaded
    type: "WEEK" // The data range
}
```
`400` `Wrong date`
```js
{
    "statusCode": 400,
    "message": "Pas de données disponibles pour la période demandée"
}
```

## User consumption of a month
`POST` `/v1/user-consumptions/month`  
Get the user's consumption for a specific month.

**Headers**  
* `Authorization` : `Bearer <userToken>`

**Params**  
* `usagePointId` - The id of the usage point to load the consumption from.
* `date` - A date of the month to load the consumption for. Must be in ISO format.

**Response**  
`200` `Success`
```js
{
    usagePointId: 12345678912345, // The usage point id of the consumption
    days: [ // All the days of the month data
        {
            "id": 25
            "valueWatt": 12658, // The total consumption for this day
            "date": "2021-04-01" // The date of the day
        },
        {
            "id": 26
            "valueWatt": 26478, // The total consumption for this day
            "date": "2021-04-02" // The date of the day
        }
        // ...
    ],
    totalValueWatt: 751367, // The total consumption for this month
    date: "2021-04-30, // The last date of the month loaded
    type: "MONTH" // The data range
}
```
`400` `Wrong date`
```js
{
    "statusCode": 400,
    "message": "Pas de données disponibles pour la période demandée"
}
```