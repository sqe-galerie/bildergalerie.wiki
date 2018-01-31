We would like to restructure our application in a [Clean Architecture](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html) style. Additionally, we would like to have a horizontal and vertical decomposition by splitting the application into layers and slices (by business functionality). See article [Whoops! Where did my architecture go](http://olivergierke.de/2013/01/whoops-where-did-my-architecture-go/) for more information.

With the architecture change we would like to achieve the following goals:

* Place the use cases in the point of view (not the web delivery mechanism) - take a look at the structure of the source code files and you see the purpose of the application
* Decouple the application from frameworks, databases or the web
* Improve the testability on low level (make things replaceable in a easy way)

## Main principles
WIP ...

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