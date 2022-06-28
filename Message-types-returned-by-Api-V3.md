# Status general
**Status general response server**   
`{ "Status": "success", "Code": "200", "description": "Ok" }`   
`{ "Status": "error", "Code": "400", "description": "Bad Request" }`   
`{ "Status": "error", "Code": "401", "description": "Unauthorized" }`    
`{ "Status": "error", "Code": "403", "description": "Forbidden" }`   
`{ "Status": "error", "Code": "404", "description": "Not Found" }`   
`{ "Status": "error", "Code": "405", "description": "Method Not Allowed" }`   
`{ "Status": "error", "Code": "500", "description": "Internal Server Error" }`   

**Status response server of the params act:**    
`{"status":"error","code":"400","description":"Bad Request","details":"No act was defined."}`   

**Status response server of the params key:**    
`{ "status": "error", "code": "400", "description": "Bad Request", "details": "Missing argument: key" }`   

**If keyword don't belongs to the client**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "WeedmapsTest does not belong to your account." }`


# optin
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

**if the parameters status is correctly received**    
`{ "status": "error", "code": "400", "description": "Bad Request", "details": "The status parameter has no recognizable value. You can only use [true or false or 1 or 0]", "parameter received": "58" }`   

**if Already enrolled and status is Unconfirmed**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3233465987 is pending reply for the LoriTest text club." }`    
**if Already enrolled and status is Unconfirmed in this case we have to reruns the standard message**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3233465987 is pending reply for the LoriTest text club. but the message notifications are disabled" }`    

**if Already enrolled and status 5 or 0 enrolled but with padlock, We have a new business rule. When a contact do optin again from kiosk or widget, we need to reactive this number**    
`{ "status": "error", "code": "401", "description": "padlocked", "details": "3233465987 is already enrolled but the customer don’t want to receive messages (padlock in CRM). Is enrolled with the keyword LoriTest" }`    

**if Already enrolled and status is 1**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3233465987 is already a member of the LoriTest text club." }`    
**if Already enrolled and status is 1, in this case we have to reruns the standard message**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3233465987 is already a member of the LoriTest text club. The message notifications are disabled" }`    

**if the contact are optin, padlocked and optin_status 1 we going to remove the padlock from CRM and query status is error**    
`{ "status": "error", "code": "500", "description": "Internal Server Error", "details": "The contact can not be activated. Please contact support" }`    
**if the contact are optin, padlocked and optin_status 1 we going to remove the padlock from CRM**    
`{ "status": "error", "code": "200", "description": "Ok", "details": "The contact with identifier 3233465987 has been activated in LoriTest textclub and the padlock has been removed from the CRM" }`    
**if the contact are optin, padlocked and optin_status 1 we going to remove the padlock from CRM, and sms not send**    
`{ "status": "error", "code": "200", "description": "Ok", "details": "The contact with identifier 3233465987 has been activated in LoriTest textclub and the padlock has been removed from the CRM. but the sms notifications are disabled" }`    

**If optin query Procedure Result error**
`{ "status": "error", "code": "401", "description": "optin_fail", "details": "the optin process has failed with code OPRF001" }`    

**If optin is succefull but the sms notifications are disabled**
`{ "status": "error", "code": "200", "description": "success", "details": "3233465987 was added to the keyword LoriTest but the sms notifications are disabled", "ticket": "" }`    

**If optin is succefull but the message can't be sent**
`{ "status": "error", "code": "200", "description": "success", "details": "3233465987 was added to the keyword LoriTest but the message can't be sent", "ticket": "" }`    

**If optin is succefull but optin status is blocked**
`{ "status": "error", "code": "200", "description": "success", "details": "3233465987 was added to the keyword LoriTest but the customer dont want to receive messages so it's blocked", "ticket": "" }`    

**If optin is succefull but waiting confirmation**
`{ "status": "error", "code": "200", "description": "success", "details": "3233465987 was added to the keyword LoriTest and is waiting confirmation.", "ticket": "" }`    

**If optin is succefull but opted Out**
`{ "status": "error", "code": "200", "description": "success", "details": "3233465987 was added again to the keyword LoriTest", "ticket": "" }`    

**If optin is succefull**    
`{ "status": "error", "code": "200", "description": "success", "details": "3233465987 was added to the keyword LoriTest", "ticket": "" }`    

***

# ipush

**Status response server of the params phn:** not phn, empty, or bad format.  
`{"status":"error","code":"401","description":"Unauthorized","details":"Missing argument: phone or email"}`   
`{"status":"error","code":"400","description":"Bad Request","details":" is not a valid U.S. mobile number."}`   
`{"status":"error","code":"400","description":"Bad Request","details":" does not have a valid email format."}`
`{"status":"error","code":"400","description":"invalid_phone","details":" is currently in use by another user. You cannot bind a new phone."}`   

**Status response server of the params email:**    
`{"status":"error","code":"400","description":"invalid_phone","details":"dbermudez@weedmaps.com is currently in use by another user. You cannot bind a new phone."}`
`{"status":"error","code":"400","description":"invalid_email","details":"The dbermudez@weedmaps.com  does not have a valid email format."}`
`{"status":"error","code":"400","description":"invalid_phone","details":"3233465987 is not a valid U.S. mobile number."}`
`{"status":"error","code":"400","description":"invalid_phone","details":"3233465987 is not a valid U.S. mobile number. dbermudez@weedmaps.com is currently in use by another user. You cannot bind a new phone."}`
`{"status":"error","code":"400","description":"invalid_phone","details":"3233465987 is not a valid U.S. mobile number. dbermudez@weedmaps.com does not have a valid email format."}`

**If signature don't send**    
`{ "status": "error", "code": "401", "description": "image_decode_fail", "details": "Image decode fail, try to encode again and make sure arg signature structure data is like: data:image/png;base64,asdfasdfasdf" }`

**If optin is succefull**    
extra paramenter CstmFldsStatus (Custom fields: count:xvalue; updted: xvalue; valid: xvalue), pos_idStatus, treezResponse    
`{ "status": "success", "code": "400", "description": "Bad Request", "details": "3189739014 info cannot be updated. CstmFldsStatus pos_idStatus treezResponse" }`    
`{ "status": "success", "code": "400", "description": "Bad Request", "details": "3189739014 info cannot be updated. CstmFldsStatus pos_idStatus treezResponse And loyalty poitns was added to a new location created: friendly_name" }`    
`{ "status": "success", "code": "400", "description": "Bad Request", "details": "3189739014 info cannot be updated. CstmFldsStatus pos_idStatus treezResponse And loyalty poitns was updated on the location: friendly_name" }`    
`{ "status": "success", "code": "200", "description": "Ok", "details": "3189739014 info was updated. CstmFldsStatus pos_idStatus treezResponse" }`    
`{ "status": "success", "code": "200", "description": "Ok", "details": "3189739014 info was updated. CstmFldsStatus pos_idStatus treezResponse And loyalty poitns was added to a new location created: friendly_name" }`    
`{ "status": "success", "code": "200", "description": "Ok", "details": "3189739014 info was updated. CstmFldsStatus pos_idStatus treezResponse And loyalty poitns was updated on the location: friendly_name" }`    

***
# getOptinStatus
**Optin does not exist**     
`{"status":"error","code":"200","description":"Ok","details":"Optin does not exist in the database"}`   

**opted out? opted out numbers and included blocked phn for liberty accounts**     
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3189739014 has opted out of LoriTest and can only rejoin using their handset." }`    

**if Already enrolled and status is Unconfirmed**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3233465987 is pending reply for the LoriTest text club." }`    

**if Already enrolled and status is 1**    
`{ "status": "error", "code": "401", "description": "Unauthorized", "details": "3233465987 is already a member of the LoriTest text club." }`    
