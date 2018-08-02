The API is secured using the Oath2 Client Credentials flow. A token with a default lifetime of 60 mins is return after authenticating against **/connect/token** endpoint of the Security Token Server.

The recommended practice for authentication is to:

1. Make a call to the API
2. Check the response status code (401 indicates missing or expired token)
3. If a 401 response is returned:
    1. obtain a new token via the **/connect/token** endpoint
    2. retry initial call
    3. further errors are indicative of a more serious error, at this point the retry loop should exit
     

## Using Discovery
The easiest way to wire up Authentication is to use [Identity Server Token Validation](https://github.com/IdentityServer/IdentityServer4.AccessTokenValidation) helper library.  A token can be retrieved is a few lines of code:

```csharp
var discoveryClient = new DiscoveryClient(authority) {
Policy = new DiscoveryPolicy { RequireHttps = true }
};

var disco = await discoveryClient.GetAsync();

var tokenClient = new TokenClient(disco.TokenEndpoint, clientId, secret);
return (await tokenClient.RequestClientCredentialsAsync(scope)).AccessToken;
``` 



## Using HttpClient
The HttpClient method requires more setup, the key points being:

1. Setting the content type to **application/x-www-form-urlencoded**
2. Parsing the result to return the **access_token** 

```csharp
using (var httpClient = new HttpClient()) {

	var content = new StringContent($"grant_type=client_credentials&client_id={clientId}&scope={scope}&client_secret={secret}");
	content.Headers.ContentType = new MediaTypeHeaderValue("application/x-www-form-urlencoded");

	var response = await httpClient.PostAsync($"{authority}/connect/token", content);

	if (response.IsSuccessStatusCode) {
		var result = await response.Content.ReadAsStringAsync();
		return JObject.Parse(result)["access_token"].ToString();
	}

	return null;

}
```
 