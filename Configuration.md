An example configuration can be found [here](https://github.com/TomPallister/Ocelot/blob/develop/test/Ocelot.ManualTest/configuration.json).

There are two sections to the configuration. An array of ReRoutes and a GlobalConfiguration. 
The ReRoutes are the objects that tell Ocelot how to treat an upstream request. The Global 
configuration is a bit hacky and allows overrides of ReRoute specific settings. It's useful
if you don't want to manage lots of ReRoute specific settings.

```json
{
    "ReRoutes": [],
    "GlobalConfiguration": {}
}
```
#### Follow Redirects / Use CookieContainer 

Use HttpHandlerOptions in ReRoute configuration to set up HttpHandler behavior:
- _AllowAutoRedirect_ is a value that indicates whether the request should follow redirection responses.
Set it true if the request should automatically follow redirection responses from the Downstream resource; otherwise false. The default value is true.
- _UseCookieContainer_ is a value that indicates whether the handler uses the CookieContainer property to store server cookies and uses these cookies when sending requests.
The default value is true.

Here is an example configuration:

> {
>   "DownstreamPathTemplate": "/posts",
>   "DownstreamScheme": "https",
>   "DownstreamHost": "jsonplaceholder.typicode.com",
>   "DownstreamPort": 443,
>   "UpstreamPathTemplate": "/posts",
>   "UpstreamHttpMethod": [ "Get" ],
>   "QoSOptions": {
> 	"ExceptionsAllowedBeforeBreaking": 3,
> 	"DurationOfBreak": 10,
> 	"TimeoutValue": 5000
>   },
>   "HttpHandlerOptions": {
> 	"AllowAutoRedirect" : false,
> 	"UseCookieContainer": false
>   }
> }


More information on how to use these options is below..

#### Store configuration in consul

If you add the following when you register your services Ocelot will attempt to store and retrieve its configuration in consul KV store.

```csharp

var consulConfig = new ConsulRegistryConfiguration("localhost", 9500, "Ocelot");

s.AddOcelotStoreConfigurationInConsul(consulConfig);

```

I decided to create this feature after working on the raft consensus algorithm and finding out its super hard. Why not take advantage of the fact Consul already gives you this! 
I guess it means if you want to use Ocelot to its fullest you take on Consul as a dependency for now.

This feature has a 3 second ttl cache before making a new request to your local consul agent.