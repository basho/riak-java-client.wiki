_**Note**: This document is for the 2.x Java Client series._

[Cluster with single default Node](#example1)<br />
[Cluster with single configured Node](#example2)<br />
[Cluster with multiple Nodes](#example3)<br />


<a name="example1"/>
## Cluster with single default Node

```java
import com.basho.riak.client.core.RiakCluster;
import com.basho.riak.client.core.RiakNode;
import java.net.UnknownHostException;

public class RiakClusters {
    public static void main(String [] args) throws UnknownHostException {

        // Riak Cluster with defaults (127.0.0.1:8087)
        RiakNode defaultNode = new RiakNode.Builder().build();
        RiakCluster defaultNodeCluster = RiakCluster.builder(defaultNode).build();
        defaultNodeCluster.start();

        defaultNodeCluster.shutdown();
    }
}
```
<a name="example2"/>
## Cluster with single configured Node

```java
import com.basho.riak.client.core.RiakCluster;
import com.basho.riak.client.core.RiakNode;
import java.net.UnknownHostException;

public class RiakClusters {
    public static void main(String [] args) throws UnknownHostException {

        // Riak Cluster with specified configuration
        RiakNode myNode = new RiakNode.Builder()
                .withRemoteAddress("172.16.1.34")
                .withRemotePort(8087)
                .withMinConnections(10)
                .withMaxConnections(50)
                .build();

        RiakCluster myNodeCluster = RiakCluster.builder(myNode).build();
        myNodeCluster.start();

        myNodeCluster.shutdown();
    }
}
```
<a name="example3"/>
## Cluster with multiple Nodes

By specifying a List of RiakNodes when building the RiakCluster object, you can get fail-over on operation failures, and round-robin balancing of operations across your nodes. 

When performing an operation, the RiakCluster object will retry an operation if it encounters a recoverable error. The object will retry an operation 3 times by default before reporting a failure. On each try (the initial and each re-try), a different node is selected from the list of Riak nodes. 

```java
import com.basho.riak.client.core.RiakCluster;
import com.basho.riak.client.core.RiakNode;
import java.net.UnknownHostException;

public class RiakClusters {
    public static void main(String [] args) throws UnknownHostException {

        // Riak Cluster with multiple nodes
        RiakNode.Builder nodeTemplate = new RiakNode.Builder()
                .withMinConnections(10)
                .withMaxConnections(50);
        
        LinkedList<RiakNode> nodes = new LinkedList<RiakNode>();
        nodes.add(nodeTemplate.withRemoteAddress("172.16.1.34").withRemotePort(8087).build());
        nodes.add(nodeTemplate.withRemoteAddress("172.16.1.35").withRemotePort(8087).build());
        nodes.add(nodeTemplate.withRemoteAddress("172.16.1.36").withRemotePort(8087).build());
        
        RiakCluster myCluster = RiakCluster.builder(nodes)
                .withExecutionAttempts(5)
                .build();
        myCluster.start();

        myCluster.shutdown();
    }
}
```