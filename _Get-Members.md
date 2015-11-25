###members()

#####Details
This action allows you to retrieve a full list of active text club members.

#####Request Parameters

######key
    Keyword that identifies the group you are retrieving.

######beg
    Beginning date. Accepted format is YYYY-MM-DD.

######beg
    <span style="color:#F00;">Ending date. Accepted format is YYYY-MM-DD.</span>

#####Response (json)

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
        }]
    }
