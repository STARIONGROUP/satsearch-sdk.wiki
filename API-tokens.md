# Tokens

In order to connect to the satsearch API 2 tokens are required:
  - Application Token: A token that can be requested from satsearch to integrate an application with satsearch.
  - API Token: A token that is requested by each end-user that wants to make use of satsearch. 
  
## Application Token

An **Application Token** is a token that is specific to an application that connects with the satsearch API. If you want to use this library to integrate the satsearch API in your application you will need to [request](mailto://info@satsearch.co) an **Application Token** from satsearch. Satsearch provides multiple [integrations](https://satsearch.co/integrations) and publishes them on their platform, yours can be listed there as well! 

> The [CDP4 satsearch plugin](https://satsearch.co/integrations/1) has been created with the satsearch-SDK. Watch this [Youtube video](https://www.youtube.com/watch?v=4uVmWufaoGw) to see it work.

## API Token

The end users of your integration will require their own personal token to make use of the satsearch service. In order to do so they need to first [register](https://satsearch.co/register) with satsearch.co. Once this is done they can request an **API Token** for your integration by navigation to the [integrations](https://satsearch.co/integrations) page. 

## HTTP Headers

Both tokens are sent to the API using headers. The **Application Token** is sent using the **X-APP-ID** HTTP header. The **API Token** is sent in the authentication HTTP header as a *Bearer* token. The [[HttpClientService]] sets these HTTP headers.