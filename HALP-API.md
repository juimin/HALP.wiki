## Overview details:
- Base URL for API: https://staging.halp.derekwang.net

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

## Current User Info / Change User Info  

Creates a new user within the HALP application.

    URL: 
        /users/me

    Method:
        GET | PATCH

    URL Params:
        None. GET request will use the current session to get the correct user information for the get request.

    Data Params
       PATCH:
       {
           "firstName": "newFirstName",
	   "lastName": "newLastName",
	   "occupation": "spud",
	   "email": "test@potato.com"
       }

    Success Response:
        GET:
            Code: 202 - StatusAccepted
        PATCH:
            Code: 202 - StatusAccepted

    Sample Call:
        GET:
        fetch('https://staging.halp.derekwang.net/users/me', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            }
        })


        PATCH:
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

## Generate Session  

Generate session from existing user credentials

    URL: 
        /sessions

    Method:
        POST | DELETE

    URL Params:
        None.

    Data Params
        {
            "email": "session@potato.com",
            "password": "potatopass"
        }

    Success Response:
        POST:
            Code: 202 - StatusAccepted
        DELETE:
            Code: 200 - StatusOK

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

## End User Session  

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
        fetch('https://staging.halp.derekwang.net/sessions/mine', {
            method: 'DELETE',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            }
        })

## Update Favorites   

Favorite something

    URL: 
        /favorites

    Method:
        PATCH

    URL Params:
        None.

    Data Params
        {
            "adding": true,
            "updateID": "507f1f77bcf86cd799439011"
	}

    Success Response:
        Code: 200 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/favorites', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "adding": true,
                "updateID": "507f1f77bcf86cd799439011"
            })
        })
   
   Notes:
    **Make sure to update the boards subscriber count whenever you favorite something!!!**

## Update Bookmarks   

Bookmark something 

    URL: 
        /bookmarks

    Method:
        PATCH

    URL Params:
        None.

    Data Params
        {
            "adding": true,
            "updateID": "507f1f77bcf86cd799439011"
	}

    Success Response:
        Code: 200 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/booksmarks', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "adding": true,
                "updateID": "507f1f77bcf86cd799439011"
            })
        })

    Notes:
       Not 100% about the URL since there is no favorites in main.go


## New Post   

Create a New Post 

    URL: 
        /posts/new

    Method:
        POST 

    URL Params:
        None.

    Data Params
        {
            "title": "potatopass",
	    "image_url": "http://google.com",
	    "caption": "potat",
	    "author_id": "507f1f77bcf86cd799439011",
	    "board_id": "<bson ID for a board>"
	}

    Success Response:
        Code: 200 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/posts/new', {
            method: 'POST',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "title": "potatopass",
	        "image_url": "http://google.com",
	        "caption": "potat",
	        "author_id": "507f1f77bcf86cd799439011",
	        "board_id": "<bson ID for a board>"
            })
        })

Notes:
    **Make sure to update the boards count whenever you create a new post!!!**

## Update Post   

Update an existing post 

    URL: 
        /posts/update?id=<postbsonid>

    Method:
        PATCH 

    URL Params:
        None.

    Data Params
        {
            "title": "potatopass",
	    "image_url": "http://google.com",
	    "caption": "",
	    "total_votes": 1
	}

    Success Response:
        Code: 200 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/posts/update?id=<postbsonid>', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                "title": "potatopass",
       	        "image_url": "http://google.com",
	        "caption": "",
	        "total_votes": 1
            })
        })

## Get Post

Get posts based on given post id 

    URL: 
        /posts/get?id=<postbsonid>

    Method:
        GET 

    URL Params:
        None.

    Data Params
        None.

    Success Response:
        Code: 200 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/posts/get?id=<postbsonid>', {
            method: 'GET',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            }
        })

## Get all boards    

Get all boards that exist in the application 

    URL: 
        /boards

    Method:
        GET

    URL Params:
        None.

    Data Params
        None.

    Success Response:
        Code: 200 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/boards', {
            method: 'GET',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            }
        })

## Get Single Board   

Get a single board based on a given id

    URL: 
        /boards/single?id=<boardbsonid>

    Method:
        GET 

    URL Params:
        id=[boardbsonid]

    Data Params
        None.

    Success Response:
        Code: 200 - StatusOK

    Sample Call:
        fetch('https://staging.halp.derekwang.net/boards/single?id=<boardbsonid>', {
            method: 'GET',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            }
        })

## Update Post Count 

Update post count for a given board

    URL: 
        /boards/updatepost?id=<boardbsonid>

    Method:
        PATCH 

    URL Params:
        id=[boardbsonid]

    Data Params
        {"temp": true}

    Success Response:
        Code: 202 - StatusAccepted

    Sample Call:
        fetch('https://staging.halp.derekwang.net/boards/subscriber?id=<postbsonid>', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                {"temp": true}
            })
        })


## Update Subscriber Count 

Update subscriber count for a given board

    URL: 
        /boards/updatesubscriber?id=<boardbsonid>

    Method:
        PATCH 

    URL Params:
        id=[boardbsonid]

    Data Params
        {"temp": true}

    Success Response:
        Code: 200 - StatusOK

    Sample Call:
        fetch('https://staging.halp.derekwang.net/boards/subscriber?id=<postbsonid>', {
            method: 'PATCH',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                {"temp": true}
            })
        })


## Create Board 

Create a new board within the HALP application

    URL: 
        /boards/createboard
    Method:
        PATCH 

    URL Params:
        None.

    Data Params
        {
	    "title": "Test Proper Board",
	    "description": "This is a test board. Do what you will!",
            "image": "<some image url>"
        }

    Success Response:
        Code: 201 - StatusCreated

    Sample Call:
        fetch('https://staging.halp.derekwang.net/boards/createboard', {
            method: 'POST',
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json',
            },
            body: JSON.stringify({
                {
	            "title": "Test Proper Board",
	            "description": "This is a test board. Do what you will!",
                    "image": "<some image url>"
                }
            })
        })