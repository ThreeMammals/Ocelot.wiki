Ocelot currently supports the use of bearer tokens with Identity Server and normal JWTs such as Auth0. In order to identity a ReRoute as authenticated it needs the following
configuration added.

In this example the Provider is specified as IdentityServer. This string is important 
because it is used to identity the authentication provider (as previously mentioned in
the future there might be more providers). Identity server requires that the client
talk to it so we need to provide the root url of the IdentityServer as ProviderRootUrl.
IdentityServer requires at least one scope and you can also provider additional scopes.
Finally if you are using IdentityServer reference tokens you need to provide the scope
secret. 

```json
 "AuthenticationOptions": {
        "Provider": "IdentityServer",
        "AllowedScopes": [
          "some scope"
        ],
        "IdentityServerConfig": {
          "ProviderRootUrl": "http://localhost:51888",
          "ApiName": "api",
          "RequireHttps": false,
          "ApiSecret": "secret"
        }
      }
```

If you are just using JWTs for Auth0 then it will be the following..

```json
 "AuthenticationOptions": {
        "Provider": "Jwt",
        "AllowedScopes": [
          "some scope"
        ],
        "JwtConfig": {
          "Authority": "someAuthority..",
          "Audience": "someAudience..."
        }
      }
```

Ocelot will use this configuration to build an authentication handler and if 
authentication is succefull the next middleware will be called else the response
is 401 unauthorised.
