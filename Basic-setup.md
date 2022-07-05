To use openid connect with your .net core application, install the following nuget packages: 

`Microsoft.AspNetCore.Authentication.OpenIdConnect`

For .NET 6.0 and later, add the following configuration section to your `program.cs`. Or for .NET core 5 or earlies, add it to your `startup.cs`:

```csharp
   builder.AddOpenIdConnect("oidc", configuration =>
                options.ClientSecret = <my clientsecret>
                options.ClientId = <my clientsecret>;
                options.MetadataAddress = "https://some.openam.server/openam/oauth2/.well-known/openid-configuration";
                options.CallbackPath = <my callback path>;
                options.Authority = <my authority>;
                options.ResponseType = <my accepted response types>;
                options.GetClaimsFromUserInfoEndpoint = <true/false>;
                options.RequireHttpsMetadata = <true/false>; 
   );
```
| Option | Offical name | Data type | Description |
|--------|-----------|--------------|-------------|
|Authority| [Authority](https://datatracker.ietf.org/doc/html/rfc3986#page-17)| Uri | The authority part of the Uri which should be used to infer the paths for other related Uris from. For example `https://my.openam.server:5031`|
|ClientId| client Identifier | string  |The clientid used to identify the client to connect to the oidc authority. This can be empty. |
|ClientSecret| client secret |string | The secret which is being used to identify the client to connect to the oidc authority. Should be used in combination with `ClientId`|
|CallbackPath| [Redirection endpoint](https://www.rfc-editor.org/rfc/rfc6749#section-3.1.2) | uri |The endpoint which should be used to redirect the client to after the server completing its interaction with the resource owner |
| ResponseType| [Response Type](https://www.rfc-editor.org/rfc/rfc6749#section-3.1.1) | string[] | List of supported response types. |
| RequireHttpsMetadata | | Boolean | Determinates if https is required for autodiscovery (metadata). Default value is true. |


     