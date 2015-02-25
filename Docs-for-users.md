## Non-persistent endpoint

## Persistent endpoint

### Create a route

Input the name of the route you want to create

Click on the + button

### How to access the data

  Get all the data: GET http://mockr-hr.herokuapp.com/1/james/comments

  Get specific object: GET http://mockr-hr.herokuapp.com/1/james/comments?id=1

    Insert the id of the object you want to get as a url parameter

  Post new data: POST http://mockr-hr.herokuapp.com/1/james/comments

    Pass the object you want to create in the request body 

  Edit data: PUT http://mockr-hr.herokuapp.com/1/james/comments?id=3

    Insert the id of the object you want to change as a url parameter 

    Pass the new data of the object in the request body

  DELETE data: DELETE http://mockr-hr.herokuapp.com/1/james/comments?id=5

    Insert the id of the object you want to delete as a url parameter

### Params you can pass

**-createdAt**

  Values: ASC(default), DESC

  Ex: http://mockr-hr.herokuapp.com/1/james/comments?createdAt=DESC

**-updatedAt**

  Values: ASC(default), DESC
  
  Ex: http://mockr-hr.herokuapp.com/1/james/comments?updatedAt=ASC

**-start**

  Values: Any integer

  Ex: http://mockr-hr.herokuapp.com/1/james/comments?start=20

**-size**

  Values: Any integer

  Ex: http://mockr-hr.herokuapp.com/1/james/comments?size=10

**combination**

  Ex: http://mockr-hr.herokuapp.com/1/james/comments?createdAt=ASC&start=10&size=20