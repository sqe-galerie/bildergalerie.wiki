We would like to restructure our application in a [Clean Architecture](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html) style. Additionally, we would like to have a horizontal and vertical decomposition by splitting the application into layers and slices (by business functionality). See article [Whoops! Where did my architecture go](http://olivergierke.de/2013/01/whoops-where-did-my-architecture-go/) for more information.

With the architecture change we would like to achieve the following goals:

* Place the use cases in the point of view (not the web delivery mechanism) - take a look at the structure of the source code files and you see the purpose of the application
* Decouple the application from frameworks, databases or the web
* Improve the testability on low level (make things replaceable in a easy way)

## Main principles
* We define a boundary class for each application module which grants access to the use cases of the module
* The use case itself consists of the implementation, a request data structure and optionally a response data structure
* On module level we provide interfaces to access the database (called repositories, e.g. `ExhibitionRepository`)
* If the use case requires access to the current user it uses the `Authenticator` interface
* Any dependencies (Authenticator, Repositories, ...) should be passed as dependency injection
* The `Application` interface provides all boundaries
* Golden rule: Classes in the directory `classes/apps` must not have any dependency to the outside of this directory
* Below `classes/web` the implementations are located. The class `WebApplication` implements the `Application` interface and provides the wired Boundaries.
* The controller class can access the `WebApplication` object via `$this->application`

## Application use cases

### Exhibition
* Add/Update an exhibition
* Delete an exhibition
* List all exhibitions

### Pictures
* List all pictures
* List all pictures of an exhibition
* List all pictures with specific tag
* Assign a picture to an exhibition
* Add/Update a picture

### News
* Add news article
* Remove news article

### User
* Login
* Logout