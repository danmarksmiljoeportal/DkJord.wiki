# 1. Setup
Dmp.Jord.Integration.Sample is the .net core client located in the folder of the same name.

The sample app does a full authorization flow (OAuth2) and then calls the api. Please contact Danmarks Miljøportal's support at support@miljoeportal.dk to get client id and client secret for authorization.

Sample app: https://github.com/danmarksmiljoeportal/DkJord/tree/master/Sample

## How to generate C# API Client from swagger via NSwagStudio
- Download NSwagStudio and document at here: https://github.com/RicoSuter/NSwag/wiki/NSwagStudio
- After installing, using `config.nswag` file in `Dmp.Jord.Integration.Sample.Rest` folder and generate API Client. If the config.nswag file is not latest, you can go to the openapi document page (eg. https://dkjord-api.test.miljoeportal.dk/openapi) and download the latest config file.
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

