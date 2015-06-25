_**Note**: This document is for the 2.x Java Client series._

This Cookbook is intended to assist new developers using the Riak Java client by providing complete code examples. 

All of the examples are currently based on the 2.0.1 release of the client. The easiest way to incorporate this into your own project is via maven:

```xml
<dependencies>
  <dependency>
    <groupId>com.basho.riak</groupId>
    <artifactId>riak-client</artifactId>
    <version>2.0.1</version>
  </dependency>
  ...
</dependencies>
```
## Examples
* [[Creating connections to Riak with RiakClient|RiakClient & Cluster Node Builders (v2.0)]]
* [[Fetching data from Riak|Fetching-Data-from-Riak-(v2.0)]]
* [[Storing data in Riak|Storing-data-in-Riak-(v2.0)]]
* [[Creating and modifying buckets|Creating-and-modifying-buckets-(v2.0)]]
* [[Using a custom Converter to serialize & de-serialize domain objects|Using-a-custom-Converter-(v2.0)]]