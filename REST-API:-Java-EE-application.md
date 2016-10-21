Here you will find the description of all HTTP request patterns that the REST API accepts. In all of the following requests **URL_PREFIX** corresponds to **http://localhost:9090/Project01**.

# GET

## Get all the users

If you want to retrieve a list of all the users in the database (information about), you have to do the following request:

```
GET URL_PREFIX/api/users
``` 

If you want to retrieve a list of all the users in the database (information about) with a specific last name, you have to do the following request:

```
GET URL_PREFIX/api/users?byName={lastName}
``` 

If the request is correct and no error has occurred, you will receive the list of users in a JSON format (with the HTTP status code **200 OK**). Otherwise you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side. It is important to notice that you can receive an empty JSON object that indicates that the database has no user at all or nobody has the given last name in parameter.

## Get a specific user with his corresponding id in the database

If you want to retrieve information about a specific user, you have to do the following request:

```
GET URL_PREFIX/api/users/{id}
```

If the request is correct and no error has occurred, you will receive the information about the specified user (id) in a JSON format (with the HTTP status code **200 OK**). Otherwise if the given id (user) doesn't exit, you will receive a HTTP status code **404 Not Found** that indicates the server can't find the specified id. In other error cases you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side.

# POST

If you want to create a new user in the database, you have to do the following request with a header **Content-Type** that contains **application/json** to specify that you will send information in a JSON format:

```
POST URL_PREFIX/api/users
```

You must also have the following parameters in the body of your request and the two parameters **userName** and **password** can't be empty:

```
Content-Type: application/json
{
    "lastName": "{lastName}",
    "firstname": "{firstName}",
    "userName": "{userName}",
    "password": "{password}"
}
```


If the request is correct and no error has occurred, you will receive the new resource URL in the response's header **Location** (with the HTTP status code **200 OK**). Otherwise if the given id (user) doesn't exit, you will receive a HTTP status code **404 Not Found** that indicates the server can't find the specified id. In other error cases you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side.