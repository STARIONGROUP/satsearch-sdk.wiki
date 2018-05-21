The [Credentials](https://github.com/RHEAGROUP/satsearch-sdk/blob/master/satsearch-sdk/API/Credentials.cs) class is used to encapsulate the authentication [[tokens|API-tokens]] and URL of the API you would like to connect to. The [[SatSearchService]] exposes methods to query the satsearch APi, each method that queries the API takes the [Credentials](https://github.com/RHEAGROUP/satsearch-sdk/blob/master/satsearch-sdk/API/Credentials.cs) class as an argument.

```C#
var uri = new Uri("https://api.satsearch.co");
var credentials = new Credentials("API-Token", "your-Application-Token", uri);

var result = satsearchService.Search(credentials, new CancellationToken(), null);
```