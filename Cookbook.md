_**Note**: This document is for the 1.x Java Client series._

This Cookbook is intended to assist new developers using the Riak Java client by providing complete code examples. 

All of the examples are currently based on the 1.1.0 release of the client. The easiest way to incorporate this into your own project is via maven:

```xml
<dependencies>
  <dependency>
    <groupId>com.basho.riak</groupId>
    <artifactId>riak-client</artifactId>
    <version>1.1.0</version>
  </dependency>
  ...
</dependencies>
```
## Examples
* [[Obtaining an instance of a client with the RiakFactory|Client Factory]]
* [[Fetching data from Riak|Fetching-Data-from-Riak]]
* [[Storing data in Riak|Storing-data-in-Riak]]
* [[Creating and modifying buckets|Creating-and-modifying-buckets]]
* [[Using a custom Converter to serailize & de-serialize domain objects|Using-a-custom-Converter]]
* [[Using Links|Using-links]]
* [[TODO: You can help!|TODO]]