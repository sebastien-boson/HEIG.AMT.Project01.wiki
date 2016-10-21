Here you will find the description of all HTTP request patterns that the REST API accepts. In all of the following requests **URL_PREFIX** corresponds to **http://localhost:9090/Project01**.

#GET

## Get all the users

If you want to retrieve a list of all the users in the database (information about), you have to do the following request:

```
GET URL_PREFIX/api/users
``` 

If you want to retrieve a list of all the users in the database (information about) with a specific last name, you have to do the following request:

```
GET URL_PREFIX/api/users?byName=lastName
``` 

If the request is correct and no error has occurred, you will receive the list of users in a JSON format (with the HTTP status code 200 OK). Otherwise you will receive a HTTP status code 500 Internal Server Error that indicates an error server side. It is important to notice that you can receive an empty 