## Overview details:
- Base URL for API: [staging.halp.derekwang.net](staging.halp.derekwang.net)

### Status Codes:
* 200: OK - The request has succeeded. The client can read the result of the request in the body and the headers of the response.

* 201:  	Created - The request has been fulfilled and resulted in a new resource being created.

* 202: Accepted - The request has been accepted for processing, but the processing has not been completed.

* 400: Bad Request - The request could not be understood by the server due to malformed syntax. The message body will contain more information.

* 401: Unauthorized - The request requires user authentication or, if the request included authorization credentials, authorization has been refused for those credentials.

* 403:  	Forbidden - The server understood the request, but is refusing to fulfill it.

* 404:  	Not Found - The requested resource could not be found. This error can be due to a temporary or permanent condition.

* 500: Internal Server Error - Maybe D.O. went down or droplet not run. 


# Title

<Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple).>

    URL

    <The URL Structure (path only, no root url)>

    Method:

    <The request type>

    GET | POST | DELETE | PUT

    URL Params

    <If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints.>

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

    <Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be.>
        Code: 401 UNAUTHORIZED
        Content: { error : "Log in" }

    OR
        Code: 422 UNPROCESSABLE ENTRY
        Content: { error : "Email Invalid" }

    Sample Call:

    <Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable.>

    Notes:

    <This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.>
