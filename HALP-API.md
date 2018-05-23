## Overview details:
- Base URL for API: staging.halp.derekwang.net

### Status Codes:
* 200: OK - The request has succeeded. The client can read the result of the request in the body and the headers of the response.

* 201:  	Created - The request has been fulfilled and resulted in a new resource being created.

* 202: Accepted - The request has been accepted for processing, but the processing has not been completed.

* 400: Bad Request - The request could not be understood by the server due to malformed syntax. The message body will contain more information.

* 401: Unauthorized - The request requires user authentication or, if the request included authorization credentials, authorization has been refused for those credentials.

* 403:  	Forbidden - The server understood the request, but is refusing to fulfill it.

* 404:  	Not Found - The requested resource could not be found. This error can be due to a temporary or permanent condition.

* 500: Internal Server Error - Maybe D.O. went down or droplet not run. 


## Test Server Root  

Tests server to see if gateway is up and running.



    URL: 

        /

    Method:

    GET | POST | DELETE | PUT | etc.

    Required:

        None.

    Optional:

        None.

    Data Params

        None.

    Success Response:

        Code: 200
        Content: Welcome to the gateway! There is no resource here right now!

    Sample Call:

        fetch('https://staging.halp.derekwang.net', {
            method: 'GET',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
        })


## New User  

Creates a new user within the HALP application.

    URL: 

        /users

    Method:

        POST

    URL Params:

        None.

    Data Params

        {
			"email":"goodpotato@potato.com",
			"password": "potatopass",
			"passwordConf": "potatopass",
			"userName": "potat",
			"firstName":"firstPotato",
			"lastName": "lastPotato",
			"occupation": "vegetable"
	}

    Success Response:

        Code: 201 - StatusCreated

    Sample Call:

        fetch('https://staging.halp.derekwang.net/users', {
            method: 'POST',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "email":"goodpotato@potato.com",
			    "password": "potatopass",
			    "passwordConf": "potatopass",
			    "userName": "potat",
			    "firstName":"firstPotato",
			    "lastName": "lastPotato",
			    "occupation": "vegetable"
            })
        })

## Current User Info or Change Info for Existing User   

Creates a new user within the HALP application.

    URL: 

        /users/me

    Method:

        GET | PATCH

    URL Params:
        None. GET request will use the current session to get the correct user information for the get request.

    Data Params
        For PATCH:

            {
				"firstName": "newFirstName",
				"lastName": "newLastName",
				"occupation": "spud",
				"email": "test@potato.com"
    	    }

    Success Response:

        Code: 200 - StatusAccepted

    Sample Call:

        fetch('https://staging.halp.derekwang.net/users/me', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "firstName": "newFirstName",
				"lastName": "newLastName",
				"occupation": "spud",
				"email": "test@potato.com"
            })
        })

## Generate session from existing user credentials  

Generate session from existing user credentials

    URL: 

        /sessions

    Method:

        POST

    URL Params:
        None.

    Data Params
        For PATCH:

            {
				"email": "session@potato.com",
				"password": "potatopass"
    	    }

    Success Response:

        Code: 200 - StatusAccepted

    Sample Call:

        fetch('https://mywebsite.com/endpoint/sessions', {
            method: 'POST',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "email": "session@potato.com",
				"password": "potatopass"
            })
        })

## End user session  

End session for a specific user

    URL: 

        /sessions/mine

    Method:

        DELETE

    URL Params:
        None.

    Data Params
        None.

    Success Response:

        Code: 200 - StatusAccepted

    Sample Call:

        fetch('https://staging.halp.derekwang.net/sessions/me', {
            method: 'DELETE',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
        })

