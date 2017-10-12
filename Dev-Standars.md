

## Basics

#### Classes and functions follow a camelCase naming, like this:

> class modelActions

> modelFuction

> var prop;

> let longProp;

> obj = new modelActions

> objModel = new modelActions

#### Files and folder follow this notation:

> file.js

> file_special.js

> folder

> long_folder_name

#### Schemas entities follow a similar notation to files

> name:

> second_name:

> second_last_name:



***

## Models

The creation of a new model must be defined in the database as a new collection, using the base name in plural, if the new model is for animals then the collection name must be `Animals`. This is an expected naming and must be respected.

A model contains the schema `modelSchema` and a class interface `modelActions` to control the data flow, such as basic CRUD actions over the model and other useful actions related to the model

> model.js

> modelSchema = {}

> class modelActions{}

> module.exports = {modelActions,modelSchema};

### Model Actions

The model actions class implementation `modelActions` contains specific interfaces as functions that in most cases return as a callback a bool state `ok` and a message in form of a document.

The bool state `ok` is `true` if the action was successfully completed, and `false` if it failed.
The document object returned can be a DB object or a message that can contain an informative message of types: `message` or `error`

> class modelActions

> {

>     modelFunction(query,callback)
    
>     {

>        if(true) return callback(true, {message: "It is all good"});

>        else return callback(false, {error: "There's and error"});

>     }

> } 

***
## Controllers

The controllers are the end point of the routes. 

Each model `model.js` must have it's own controller `model_ctrl.js` which handles the available routes defined in the router and makes use of the model actions interface `modelActions`. 

If the controller `model_ctrl.js` handles internal CRUD methods, then it must go under `controllers/crud` or if it provides interfaces for the API it must go under `controllers/api`

The controllers receives as parameters a request `req` and a response `res` and in some cases a 'next' callback, a response must contain a status code before sending the response out.

The following codes are standards:

> `400`: bad request, incomplete request body

> `404`: not found

> `500`: internal error

> `200`: okay

Right after a status response a JSON document is expected to be sent, with the expected message 'message' 'error' or DB object 

***

## Routes

Each new router file defined under `routes/` must requiere the base router defined at `base.js`. If a new router file is created it needs to be exported into the main pipeline or router `router.js` by exporting the base object `module.exports = base`

Routes are URL paths that go to an end point at the expected receptive controller.
Routes URL paths must follow the camelCase notation, in the following order: `actionObject` or `predicateSubject`

Example:

`base.post('/newUser', user.signupUser);`

Where `'/newUser'` is the path with the standard actionObject, `action = new` and `object = user`
the receptive controller is `user` and `signupUser` the endpoint in the user controller class implementation.

Every path that goes to and end point that isn't public needs to use the `auth` middleware to validate the `authorization` token sent in the request header.

***

## Middlewares



 


