

## Basics

### All class methods follow a camelCase naming, like this:

> class modelActions

> modelFuction

> var prop;

> let longProp;

> obj = new modelActions

> objModel = new modelActions

### Files and folder follow this notation:

> file.js

> file_special.js

> folder

> long_folder_name

### Model and Schemas follow a similar notation to files

> name:

> second_name:

> second_last_name:



***

## Models

A model contains the schema `modelSchema` and a class interface `modelActions` to control the data flow, such as basic CRUD actions over the model and other useful actions related to the model

> model.js

> modelSchema = {}

> class modelActions{}

> module.exports = {modelActions,modelSchema};

### Model Actions

The model actions class implementation `modelActions` in most cases returns as a callback a bool state `ok` and a message in form of a document.

The bool state `ok` is `true` if the action was successfully completed, and `false` if it failed.
The document object can return a message that can contain an informative message `msg` or a error message `error`

> class modelActions

> {

>     modelFunction(query,callback)
    
>     {

>        if(true) return callback(true, {msg: "It is all good"});

>        else return callback(false, {error: "There's and error"});

>     }

> } 

***
## Controllers

The controllers are the end point of the routes. 

Each model `model.js` must have it's own controller `model_ctrl.js` which handles the available routes defined in the router and makes use of the model actions interface `modelActions`. 

If the controller `model_ctrl.js` handles internal CRUD methods, then it must go under `controllers/crud` or if it provides interfaces for the API it must go under `controllers/api`

The controllers receive as params a request `req` and a response `res`, a response must contain a status code before sending.

The following codes are standards:

> 400: bad request, incomplete request body

> 404: not found

> 500: internal error

> 200: okay

the response after a status must send a JSON document, with the expected message 'msg' 'error' or object 

 


