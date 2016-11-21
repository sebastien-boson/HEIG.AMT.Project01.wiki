# Postman script

If you want to test the REST API with a Postman script, you have to click the button below to import all the HTTP requests in your Postman application.

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/1cfd7fc92cac8ae82514)

You must also set up a new environment and add a new variable in this environment. To do that go to **Manage Environments** in the menu represented by a **cogwheel** (at the top right). Now click the button **Add** and enter **AMT-2016-local-wildfly-Project01** for the new Environment Name (you can also specify an other name). In the same time you must add a new variable by enter a key/value association. Enter for the key **URL_PREFIX** and for the value **http://localhost:9090/Project01**. When you have finished, press the button **Add**. Now you can close the window and go back to the main application. At the end ensure that the new environment is active by selecting it in the drop-down menu (at the top right).

If you need more information about this procedure, you can go to [Postman Docs](https://www.getpostman.com/docs/environments).

# Description of the REST API

Below you will find the description of all HTTP request patterns that the REST API of the Java EE application accepts. In all of the following requests **URL_PREFIX** corresponds to **http://localhost:9090/Project01** according to the previous presented Postman configuration (variable with key/value).

## GET

### Get all the users

If you want to retrieve a list of all the users in the database (information about), you have to do the following request:

```
GET URL_PREFIX/api/users
``` 

If you want to retrieve a list of all the users in the database (information about) with a specific last name, you have to do the following request:

```
GET URL_PREFIX/api/users?byName={lastName}
``` 

If the request is correct and no error has occurred, you will receive the list of users in a JSON format (with the HTTP status code **200 OK**). Otherwise you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side. It is important to notice that you can receive an empty JSON object that indicates that the database has no user at all or nobody has the given last name in parameter.

### Get a specific user

If you want to retrieve information about a specific user in the database with his id, you have to do the following request:

```
GET URL_PREFIX/api/users/{id}
```

If the request is correct and no error has occurred, you will receive the information about the specified user (id) in a JSON format (with the HTTP status code **200 OK**). Otherwise if the given id (user) doesn't exit, you will receive a HTTP status code **404 Not Found**. In other error cases you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side.

## POST

### Create a new user

If you want to create a new user in the database, you have to do the following request with a header **Content-Type** that contains **application/json** to specify that you will send information in a JSON format:

```
POST URL_PREFIX/api/users
```

You must also have the following parameters in the body of your request, have a value for the two parameters **userName** and **password** and have not too long contents for all parameters (max **60** characters):

```
Content-Type: application/json
{
    "lastName": "{lastName}",
    "firstName": "{firstName}",
    "userName": "{userName}",
    "password": "{password}"
}
```

If the request is correct and no error has occurred, you will receive the new resource URL in the response's header **Location** (with the HTTP status code **201 CREATED**). Otherwise if the given parameters are incorrect (one or several parameters are missing, **userName** or/and **password** parameter(s) are empty or one or several parameter's contents are too long), you will receive a HTTP status code **400 Bad Request**. If the user that you want to create already exists in the database (already the same given user name), you will receive a HTTP status code **409 Conflict**. In other error cases you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side.

## PUT

### Update the information about an user (with a full update)

If you want to update all the information about a specific user in the database with his id, you have to do the following request with a header **Content-Type** that contains **application/json** to specify that you will send information in a JSON format:

```
PUT URL_PREFIX/api/users/{id}
```

You must also have the following parameters in the body of your request, have a value for the two parameters **userName** and **password** and have not too long contents for all parameters (max **60** characters):

```
Content-Type: application/json
{
    "lastName": "{lastName}",
    "firstName": "{firstName}",
    "userName": "{userName}",
    "password": "{password}"
}
```

If the request is correct and no error has occurred, you will just receive a HTTP status code **200 OK**. Otherwise if the specified id (user) doesn't exist in the database, you will receive a HTTP status code **404 Not Found**. If the given parameters are incorrect (one or several parameters are missing, **userName** or/and **password** parameter(s) are empty or one or several parameter's contents are too long), you will receive a HTTP status code **400 Bad Request**. If the new given user name already exists for an other user in the database, you will receive a HTTP status code **409 Conflict**. In other error cases you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side.

## DELETE

### Delete an user

If you want to delete a specific user in the database with his id, you have to do the following request:

```
DELETE URL_PREFIX/api/users/{id}
```

If the request is correct and no error has occurred, you will just receive a HTTP status code **200 OK**. Otherwise if the specified id (user) doesn't exist in the database, you will receive a HTTP status code **404 Not Found**. In other error cases you will receive a HTTP status code **500 Internal Server Error** that indicates an error server side.