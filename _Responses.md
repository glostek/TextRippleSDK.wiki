#Responses

All responses are in the form of a JSON string. Within each returned JSON, two parameters will always exist: __status__ and __code__. 

__status__ will either be success or error.

__code__ will match the basic HTTP response codes. Below is a list of the possible codes and what they mean.

200 = Ok  
400 = Bad Request  
401 = Unauthorized  
403 = Forbidden  
404 = Not Found  
405 = Method Not Allowed  
500 = Internal Server Error  