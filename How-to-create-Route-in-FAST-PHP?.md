To create route in FAST-PHP. Follow the below steps;

***
Fast-Php provides a class `Router` which contains static methods get(), post(), put(), delete(), merge() to create route. 

Go to index.php and create routes

`Route::get("/url", HomeService::class."@hanleUrl", $middlewares = [])`

By default all the urls are prefixed by `api/` So in the browser, you will pass `http://localhost/api/url`

## Points for creating routes:
* You need to provide fully qualified path of Callback Class and concat this with @ with the required function as second parameter.
* If you want to add middlewares in the route, pass it in Array as third parameter.
* Router class supports GET, POST, PUT, DELETE, MERGE requests. All routes are created separately with provided methods.



