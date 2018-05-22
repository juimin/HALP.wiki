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

    id=[integer]

    Optional:

    photo_id=[alphanumeric]

    Data Params

    <If making a post request, what should the body payload look like? URL Params rules apply here too.>

    Success Response:

    <What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect!>
        Code: 200
        Content: { id : 12 }

    Error Response:

    None.

    Sample Call:

    <
    $.getJSON('https://staging.halp.derekwang.net/')
     .then(({ }) => this.setState({ }));
    >

    Notes:

    None.