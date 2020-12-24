# 1. Setup

Sample app: https://github.com/danmarksmiljoeportal/DkJord/tree/master/Sample

The sample app does a full authorization flow (OAuth2) and then makes a request to [DKJord API (dev)](https://jorddev-api.azurewebsites.net/). Please contact Danmarks Miljøportal's support at support@miljoeportal.dk to get client id and client secret for the authorization.

## How to generate C# API Client from swagger via NSwagStudio
- With NSwag, you don't need an existing API—you can use third-party APIs that incorporate Swagger and generate a client implementation. NSwag allows you to expedite the development cycle and easily adapt to API changes.
- Download NSwagStudio and document at here: https://github.com/RicoSuter/NSwag/wiki/NSwagStudio
- After installing, use the `config.nswag` file in `Dmp.Jord.Integration.Sample.Rest` folder to generate API Client. If the config.nswag file is not latest, you can go to the openapi document page (eg. https://dkjord-api.test.miljoeportal.dk/openapi) and download the latest config file.
- If there is any issue with `Required = Newtonsoft.Json.Required.DisallowNull` when trying to generate the code (please refer to https://github.com/RicoSuter/NSwag/issues/1991).

# 2. OAuth authorization
The image below describes how the sample app requests authorization code and access token.

![](https://github.com/danmarksmiljoeportal/DkJord/blob/master/auth%20flow.PNG)

1. Sample app opens a browser tab with the authorization request ([https://log-in.test.miljoeportal.dk/runtime/oauth2](https://log-in.test.miljoeportal.dk/runtime/oauth2)).
2. Authorization endpoint receives the authorization request, authenticates the user, and obtains authorization. Authenticating the user may involve chaining to other authentication systems.
3. Authorization server issues an authorization code to the redirect URI ([https://127.0.0.1:7890](https://127.0.0.1:7890)).
4. Client receives the authorization code from the redirect URI.
5. Client app presents the authorization code at the token endpoint.
6. Token endpoint validates the authorization code and issues the tokens requested.

# 3. Jord Api Client

The JordClient code is generated based on the config.nswag by using NSwagStudio. The client code exposes an easy way to get started consuming API's via a provided end point.

How to initialize a JordClient:

       var apiUrl = "https://jorddev-api.azurewebsites.net/";
       var jordClient = await RestFactory.CreateAsync(apiUrl);
 
***

       public static async Task<JordClient> CreateAsync(string apiUrl)
        {
            var oidcClient = InitializeLoginClient();

            Console.WriteLine("Logging in");
            var loginResult = await Login(oidcClient);

            // Request a new access token using the refresh token if it is expired.
            //var refreshResult = await oidcClient.RefreshTokenAsync(loginResult.RefreshToken);
            //Console.WriteLine(refreshResult.IdentityToken);

            var httpClient = new HttpClient();
            httpClient.SetBearerToken(loginResult.AccessToken);

            Console.WriteLine("Initializing Jord client");
            var jordClient = new JordClient(apiUrl, httpClient);

            return jordClient;
        }

After logining with the oidcClient(we've already setup this), httpClient will consume the AccessToken returned after the authorization as a bearer token to create a JordClient. After creating the JordClient successfully, you can use all the methods the client exposes itself.

For example: jordClient.IsAliveAsync(), jordClient.GetClaimsAsync()...

