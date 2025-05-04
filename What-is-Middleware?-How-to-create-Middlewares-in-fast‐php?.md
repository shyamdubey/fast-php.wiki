Middlewares are like request interceptors in Fast-Php. You can create your own middlewares by implementing the `MiddlewareInterface`. This interface has one function `handle(Request $request)`. The type of $request is Core\Http\Request. 

Request class provides functions by which you can modify the request_body, headers, params of the incoming request. 

*Request::get_params() : array
*Request::get_body() : jsonObject
*Request::get_headers() :array


Return type of handle(Request $req) is Request. 

You can add as many Middlewares as you want for your routes. 

For Example:

## Create AuthMiddleware
This middleware is used to intercept the request for checking whether the request is authorized or not.

#### Steps for creating middlewares
* Navigate to src/app directory and create a folder Middleware 
* Create a file AuthMiddleware.php 

namespace App\Middleware;

class AuthMiddleware implements MiddlwareInterface
{
   public function handle(Request $req):Request
   {

      $headers = Request::get_headers();
      if(isset($headers['Authorization']))
      {
         //code to verify the token here.

      }
      else 
     {
        throw new UnauthorizedException("Unauthorized Access");
     }

   }

}




This way you can create as many middlewares, as you want.