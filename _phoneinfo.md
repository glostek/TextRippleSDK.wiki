##phoneinfo()

####Details
This action allows you to retrieve a full list of active text club members. The date parameters allow you to specify a timeframe that corresponds to your customer's opt-in date.

####Request Parameters

#####phn
    String [Required]
    10 digit customer phone number.

####Response
The response is returned as JSON string.

    {
        "status":"success",
        "code":"200",
        "description":"Ok",
        "members":[{
            "phn":"8885550001",
            "opt_in_dte":"2015-10-15",
            "firstname":"John",
            "lastname":"Doe",
            "email":"johndoe@example.com",
            "gender":"m",
            "address":null,
            "city":null,
            "county":null,
            "state":"NC",
            "zipcode":"55555",
            "country":"USA",
            "dob":"1975-05-10",
            "anniversary":null
        },{
            "phn":"8885550002",
            "opt_in_dte":"2015-10-16",
            "firstname":"Jane",
            "lastname":"Doe",
            "email":"janedoe@example.com",
            "gender":"f",
            "address":null,
            "city":null,
            "county":null,
            "state":"NC",
            "zipcode":"55555",
            "country":"USA",
            "dob":"1980-02-21",
            "anniversary":null
        }]
    }
