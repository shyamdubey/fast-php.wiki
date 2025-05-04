To create route in FAST-PHP. Follow the below steps;

***
Fast-Php provides a class `Router` which contains static methods get(), post(), put(), delete(), merge() to create route. 

Go to index.php and create routes

`Route::get("/url", HomeService::class."@handleUrl", $middlewares = [])`

You will pass `http://localhost/url` and the application will serve the method handleUrl of HomeService class.

## Points for creating routes:
* You need to provide fully qualified path of Callback Class and concat this with @ with the required function as second parameter.
* If you want to add middlewares in the route, pass it in Array as third parameter.
* Router class supports GET, POST, PUT, DELETE, MERGE requests. All routes are created separately with provided methods.


## Get Route Variables in Class Function

Suppose you have created a route 
Route::get("/user/{username}", User service::class."@get_user_by_username");

Now you will be thinking how you can get the value of {username}? You simple place a $params variable in function like that. 


function get_user_by_username($params)
{

  $username = $params['username'];

}


To get the request body. Either you can call Request::get_body() or $params['request_body']


