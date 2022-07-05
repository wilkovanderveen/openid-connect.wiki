To use the automatic configuration discovery feature in an .net core application, use the `MetadataAddress` property and set it to the url where your authentication provider is providing the metadata from: for example `https://some.openam.server/openam/oauth2/.well-known/openid-configuration` 

```csharp
  builder.AddOpenIdConnect("oidc", options =>
            {
                options.ClientSecret = <my clientsecret>
                options.ClientId = <my clientsecret>;
                options.MetadataAddress = "https://some.openam.server/openam/oauth2/.well-known/openid-configuration";
                options.CallbackPath = <my callback path>;
                options.Authority = <my authority>;
                options.ResponseType = <my accepted response types>;
                options.GetClaimsFromUserInfoEndpoint = <true/false>;
                options.RequireHttpsMetadata = <true/false>;             
            });
```

This allows for getting the settings in `options.Configuration` from the given URL.
> NOTE: Do not set any of the properties in configuration property manually because then the configuration will be taken from the manual settings.
