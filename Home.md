## Authentication
Before using the API, you must have a valid **client_id** and **secret** which can be obtained under the Administration Section of the myFastway portal.

Please see the [Authentication](/mindfulsoftware/myFastway.ApiClient/wiki/Authentication) for obtaining an renewing an access_token

## Endpoints
The following Endpoints are available within the myFastway API:

Endpoint  | GET | POST | PUT | DELETE
--------- | :---:| :---:| :---:| :---:
[Contacts](/mindfulsoftware/myFastway.ApiClient/wiki/Contacts) | X | X | X | X


## Paging
Where indicated, endpoints returning collections implement paging.  By default, the endpoint will return the first 1000 rows of a collection.  To return subsequent rows, zero index based **pageNumber** query param should be appended to the url.  e.g. to return the second page of Contacts the url should be

/api/contacts<b>?pageNumber=1</b>