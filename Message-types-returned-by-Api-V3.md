# optin

**Status response server of the params act:** not act.  
`{"status":"error","code":"400","description":"Bad Request","details":"No act was defined."}`   

**Status response server of the params key:** not key.  
`{ "status": "error", "code": "400", "description": "Bad Request", "details": "Missing argument: key" }`   

**If keyword don't belongs to the client**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "WeedmapsTest does not belong to your account." }`

**Status response server of the params phn:** not phn, empty, or bad format.  
`{"status":"error","code":"401","description":"Unauthorized","details":"Missing argument: phone or email"}`   
`{"status":"error","code":"400","description":"Bad Request","details":" is not a valid U.S. mobile number."}`   
`{"status":"error","code":"400","description":"Bad Request","details":" does not have a valid email format."}`

**If account is blocked**: That action depend if cid register is api_v3_client_blocked_tbl table   
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "miaaaa0001 is blocked for this request." }`   

**Status response server of the params status:** true or false or 1 or 0.  
`{ "status": "error", "code": "400", "description": "Bad Request", "details": "The status parameter has no recognizable value. You can only use [true or false or 1 or 0]", "parameter received": "58" }`   

**If email already exists in our system.**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "dbermudez@weedmaps.com already exists in our system. Please enter a different email address." }`    

checking if the parameters status is correctly received




**Status general response server**   
`{ "Status": "success", "Code": "200", "description": "Ok" }`   
`{ "Status": "error", "Code": "400", "description": "Bad Request" }`   
`{ "Status": "error", "Code": "401", "description": "Unauthorized" }`    
`{ "Status": "error", "Code": "403", "description": "Forbidden" }`   
`{ "Status": "error", "Code": "404", "description": "Not Found" }`   
`{ "Status": "error", "Code": "405", "description": "Method Not Allowed" }`   
`{ "Status": "error", "Code": "500", "description": "Internal Server Error" }`   

# ipush
Test
# getOptinStatus
Test