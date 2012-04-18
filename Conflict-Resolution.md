
## Eventual Consistency and you

Riak, except in the most basic use cases, is an eventually consistent system. If you're not familiar with the concept a read of our [wiki entry on the subject](http://wiki.basho.com/Eventual-Consistency.html) is in order. 

To deal with conflict resolution, the Java client provides the [Resolver<T> interface](http://basho.github.com/riak-java-client/1.0.5/index.html) which allows you to provide code to resolve sibling records returned by Riak. If you do not supply a Resolver the [DefaultResolver](http://basho.github.com/riak-java-client/1.0.5/index.html) is used, which simply throws an exception if siblings are present.

_(coming soon)_