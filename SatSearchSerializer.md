The satsearch API is exposed over HTTP and uses [JSON](http://json.org/) to serialize the data. The [SatSearchSerializer](https://github.com/RHEAGROUP/satsearch-sdk/blob/master/satsearch-sdk/API/SatSearchSerializer.cs) is used to deserialize the JSON that is serviced by the API. The SatSearchSerializer implements the [ISatSearchSerializer](https://github.com/RHEAGROUP/satsearch-sdk/blob/master/satsearch-sdk/API/ISatSearchSerializer.cs) interface and is injectable using [MEF](https://docs.microsoft.com/en-us/dotnet/framework/mef/).

The ISatSearchSerializer is a dependency of the [[SatSearchService]], the [[SatSearchService]] uses it to deserialize the JSON and transform it into the appropriate satsearch model objects.

> An API developer does not need to use SatSearchSerializer directly, it only needs to be provided to the [[SatSearchService]], preferable by means of dependency injection using a framework like [MEF](https://docs.microsoft.com/en-us/dotnet/framework/mef/).

Both string and stream deserialization are supported by the ISatSearchSerializer interface. When possible stream deserialization should be used, this has better performance than string deserialization.

```C#
var serializer = new SatSearchSerializer();
var productResult = serializer.DeserializeProductResult(stream);
```

> The popular [Json.NET](https://www.newtonsoft.com) library is used by the satsearch-SDK