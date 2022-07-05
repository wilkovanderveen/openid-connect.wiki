To use openid connect with your .net core application, install the following nuget packages: 

`Microsoft.AspNetCore.Authentication.OpenIdConnect`

  

  options.ClientSecret = <my clientsecret>
                options.ClientId = <my clientsecret>;
                options.MetadataAddress = "https://some.openam.server/openam/oauth2/.well-known/openid-configuration";
                options.CallbackPath = <my callback path>;
                options.Authority = <my authority>;
                options.ResponseType = <my accepted response types>;
                options.GetClaimsFromUserInfoEndpoint = <true/false>;
                options.RequireHttpsMetadata = <true/false>;      