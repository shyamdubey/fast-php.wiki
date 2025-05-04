# Response::json(HttpStatus, $data);

This function is used to return the Response back to the user in form of json. 

It takes two parameters 
* HttpStatus
* Data


You can call this function at any place in your code. It will return the json output and will stop the further execution.

if($condition)
{
   Response::json(HttpStatus::OK, ["message"=>"We have done this"]);

}

### Output
`
{
   "message":"We have done this"
}`