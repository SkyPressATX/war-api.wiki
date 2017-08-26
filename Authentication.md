# JWT
The WAR API has JWT built in, so any request will need to have a JWT header passed in.

## Get JWT Token
To get the JWT token for an authorized user, create a __POST__ request to `[your-namespace]/[your-version]/login` with request headers:
* __username__ - username of user
* __password__ - pass of user
  
This will return a jwt string, store this string for use in your application

## Using the JWT Token
Any request needs JWT authentication through a `Authorization` header:
```
Authorization Bearer [jwt-token]
```