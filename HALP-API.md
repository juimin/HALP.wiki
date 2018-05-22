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

    Error Response:

        None.

    Sample Call:

        `$.getJSON('https://staging.halp.derekwang.net/')
          .then(({ }) => this.setState({ }));`

    Notes:

        None.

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

    Error Response:

        None.

    Sample Call:

        `$.getJSON('https://staging.halp.derekwang.net/')
          .then(({ }) => this.setState({ }));`

    Notes:

        None.