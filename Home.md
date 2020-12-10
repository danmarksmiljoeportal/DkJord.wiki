DKJord API integration guide

# 1. The code

## .net core client with security
Dmp.Examples.xxxxxx is the The .net core client is located in the folder of the same name.

It does a full codeflow login and then calls the DKJord REST API. Remember to look into "1. Security and access to the endpoint" as you would need the client id and secret.

It is located in the folder DMP.examples.GrundriskIntegration and it is also found here:

https://github.com/danmarksmiljoeportal/DKJord/tree/master/Dmp.Examples.xxxxxxxxxxxxxxxxxx

## How to generate C# API Client from swagger via NSwagStudio
- Download NSwagStudio and document at here: https://github.com/RicoSuter/NSwag/wiki/NSwagStudio
- After installing, using `xxxxxxxxxxxxxxxxxClient.nswag` file in `Dmp.Examples.xxxxxxxxxxxxxxIntegration` folder and generate API Client
- There is issue with `Required = Newtonsoft.Json.Required.DisallowNull` when generate the code (https://github.com/RicoSuter/NSwag/issues/1991 ). So, we need to add custom json settings for API Client
```csharp
public partial class GrundriskClient
{
    partial void UpdateJsonSerializerSettings(JsonSerializerSettings settings)
    {
        settings.ContractResolver = new SafeContractResolver();
    }
}

public class SafeContractResolver : DefaultContractResolver
{
    protected override JsonProperty CreateProperty(MemberInfo member, MemberSerialization memberSerialization)
    {
        var jsonProp = base.CreateProperty(member, memberSerialization);
        jsonProp.Required = Required.Default;
        return jsonProp;
    }
}
```
- Refer the example `xxxxxxxxxxxxxxxxxxxxxxClient.cs` and `xxxxxxxxxxxxxxxxxxxxxClient.Setting.cs` in code

## Spa that show data
The code consist of a SPA using Angular which shows how to fetch data and a .net core client and has no security included and is is intended to show how data can be displayed.



# 2. Security and access to the endpoint

In order to communicate with the endpoint `/screenings/preliminary` the code has to use the OAUTH codeflow against the endpoint. That means you have to contact DMP for registration on the DMP useradm for both test and production.

You will need the role miljoe_grundrisk_foreloebigscreening in order to acces the endpoint. 

Please contact Danmarks Mlijøportal's support at support@miljoeportal.dk to get a client id and client secret for authorization.

## API urls

| Environment | Url |Swagger | Swagger definintion|
| ----------- | ---------------- |----|---|
| TEST        |  xxxxxxxxxxxxxxxxx | xxxxxxxxxxxxxxxx | xxxxxxxxxxxxxxxx |
| DEMO        |  xxxxxxxxxxxxxxxxx | xxxxxxxxxxxxxxxx | xxxxxxxxxxxxxxxx |
| PROD        |  xxxxxxxxxxxxxxxxx | xxxxxxxxxxxxxxxx | xxxxxxxxxxxxxxxx |

## Web urls

| Environment | Url |
| ----------- | ---------------- |
| TEST        |  |
| DEMO        |  |
| PROD        |  |


