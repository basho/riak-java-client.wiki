# Riak Java Client 2.0 Frequently Asked Questions

## Protocol Support

### Does Riak Java Client 2.0 support HTTP?

No. Version 2.0+ of the client only supports Riak's Protocol Buffers and Term-to-Binary encoding protocols. 

## Load Balancing

### Can I connect the client to multiple Riak nodes?

Yes.  To use it you can pass multiple node addresses to [RiakClient](http://basho.github.io/riak-java-client/2.1.1/com/basho/riak/client/api/RiakClient.html#newClient-int-java.util.List-) and [RiakCluster](http://basho.github.io/riak-java-client/2.1.1/com/basho/riak/client/core/RiakCluster.Builder.html#Builder-com.basho.riak.client.core.RiakNode.Builder-java.util.List-) builders. 

### Does the client do any load balancing?

Yes, if provided multiple Riak nodes it will round-robin operations between them for load balancing and liveliness purposes.

### How does the client test for node liveliness?

Each client RiakNode object runs a [HealthMonitoring thread](https://github.com/basho/riak-java-client/blob/riak-client-2.1.1/src/main/java/com/basho/riak/client/core/RiakNode.java#L1088-L1126) that keeps track of significant events.  If a node's behavior meets any of the following criteria, the client will remove the node from the load balancer's rotation until it is deemed safe. 

 - 5+ recently closed connections within 3 seconds
 - 2+ consecutive failed connections
 - 6+ consecutive failed operations

The node will be added back to the load balancer rotation when it passes a health check.

### What health checks are available?

The default health check is a simple [PingHealthCheck](http://basho.github.io/riak-java-client/2.1.1/com/basho/riak/client/core/netty/PingHealthCheck.html), which pings the server. 

A [StoreValueHealthCheck](http://basho.github.io/riak-java-client/2.1.1/com/basho/riak/client/core/netty/StoreValueHealthCheck.html) is also available, which will also test deeper into Riak, but at the expense of an additional operation on the database.

Users may also provide their own health check by implementing the [HealthCheckFactory](http://basho.github.io/riak-java-client/2.1.1/com/basho/riak/client/core/HealthCheckFactory.html) interface, and extending the [HealthCheckDecoder](http://basho.github.io/riak-java-client/2.1.1/com/basho/riak/client/core/netty/HealthCheckDecoder.html) class (see the [StoreValueHealthCheck class](https://github.com/basho/riak-java-client/blob/riak-client-2.1.1/src/main/java/com/basho/riak/client/core/netty/StoreValueHealthCheck.java) for implementation details).

