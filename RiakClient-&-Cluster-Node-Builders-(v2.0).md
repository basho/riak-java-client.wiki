_**Note**: This document is for the 2.x Java Client series._

[Client with single Node](#example1)<br />
[Client with multiple Nodes](#example2)<br />
[Client with multiple Nodes and custom settings](#example3)<br />


<a name="example1"/>
## Client with single Node

Building a [RiakClient](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakClient.html) object with a single node.

```java
import java.net.UnknownHostException;
import com.basho.riak.client.core.RiakClient;

public class RiakClusters {
    public static void main(String [] args) throws UnknownHostException {

        // Riak Client with supplied IP and Port
        RiakClient client = RiakClient.newClient(8087, "172.16.1.34");

        client.shutdown();
    }
}
```
<a name="example2"/>
## Client with multiple nodes

By specifying multiple nodes you can get fail-over on operation failures (retry failed operation on different node), and round-robin balancing of operations across your nodes. 

When performing an operation, a [RiakCluster](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakCluster.html) object internal to the client will retry an operation on a different node if it encounters a recoverable error. The object will try an operation 3 times by default before reporting a failure. 

```java
import java.net.UnknownHostException;
import com.basho.riak.client.core.RiakClient;

public class RiakClusters {
    public static void main(String [] args) throws UnknownHostException {

        // Riak Client with multiple node connections
        LinkedList<String> ipAddresses = new LinkedList<String>();
        ipAddresses.add("172.16.1.34");
        ipAddresses.add("172.16.1.35");
        ipAddresses.add("172.16.1.36");

        RiakClient myNodeClient = RiakClient.newClient(8087, ipAddresses);

        myNodeClient.shutdown();
    }
}
```
<a name="example3"/>
## Cluster with multiple Nodes and custom settings

By building a List of [RiakNode](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakNode.html)s, and then building a [RiakCluster](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakCluster.html) object we can specify custom min and max connection #'s, and retry # settings. 

```java
import com.basho.riak.client.core.RiakClient;
import com.basho.riak.client.core.RiakCluster;
import com.basho.riak.client.core.RiakNode;
import java.net.UnknownHostException;

public class RiakClusters {
    public static void main(String [] args) throws UnknownHostException {

        // Riak Client with multiple nodes and custom settings

        // Keep 10-50 connections to each node.
        RiakNode.Builder nodeTemplate = new RiakNode.Builder()
                .withMinConnections(10)
                .withMaxConnections(50);

        // Create a list of 3 nodes to connect to.
        LinkedList<RiakNode> nodes = new LinkedList<RiakNode>();
        nodes.add(nodeTemplate.withRemoteAddress("172.16.1.34").withRemotePort(8087).build());
        nodes.add(nodeTemplate.withRemoteAddress("172.16.1.35").withRemotePort(8087).build());
        nodes.add(nodeTemplate.withRemoteAddress("172.16.1.36").withRemotePort(8087).build());

        // Increase the # of execution attempts (retries) to 5, from the default of 3
        RiakCluster myCluster = RiakCluster.builder(nodes)
                .withExecutionAttempts(5)
                .build();

        // RiakCluster must be started before given to RiakClient ctor.
        myCluster.start();

        RiakClient myCustomClient = new RiakClient(myCluster);

        myCustomClient.shutdown();
    }
}
```

You can visualize the [RiakNode](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakNode.html), [RiakCluster](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakCluster.html), and [RiakClient](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/RiakClient.html) objects working together with this graph:

![RiakClient Model](http://brianroach.info/blog/wp-content/uploads/2013/10/RJC2.png)