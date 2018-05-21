The satsearch API is exposed over HTTP. The [HttpClientService](https://github.com/RHEAGROUP/satsearch-sdk/blob/master/satsearch-sdk/API/HttpClientService.cs) class is used to create a reusable instance of the [HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) class. The HttpClientService implements the [IHttpClientService](https://github.com/RHEAGROUP/satsearch-sdk/blob/master/satsearch-sdk/API/IHttpClientService.cs) interface and is injectable using [MEF](https://docs.microsoft.com/en-us/dotnet/framework/mef/).

The IHttpClientService is a dependency of the [[SatSearchService]], the [[SatSearchService]] uses it as a factory to create and request an HttpClient with the approriate HTTP headers set, such as the [[API-Tokens]].

> An API developer does not need to use HttpClientService directly, it only needs to be provided to the [[SatSearchService]], preferable by means of dependency injection using a framework like [MEF](https://docs.microsoft.com/en-us/dotnet/framework/mef/).

```C#
var uri = new Uri("https://api.satsearch.co");
var credentials = new Credentials("API-Token", "your-Application-Token", uri)

var httpClientService = HttpClientService();
var httpClient = httpClientService.QueryHttpClient(credentials);
```