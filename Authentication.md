The API is secured using the Oath2 Client Credentials flow. A token with a default lifetime of 60 mins is return after authenticating against **/connect/token** endpoint of the Security Token Server.

The recommended practice for authentication is to:

1. Make a call to the API
2. Check the response status code (401 indicates missing or expired token)
3. If a 401 response is returned:
     a) obtain a new token via the **/connect/token** endpoint
     b) retry initial call
     c) further errors are indicative of a more serious error, at this point the retry loop should exit
     


 