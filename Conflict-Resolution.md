_**Note**: This document is for the 1.x Java Client series._

## Eventual Consistency and you

Riak, except in the most basic use cases, is an eventually consistent system. If you're not familiar with the concept a read of our [wiki entry on the subject](http://wiki.basho.com/Eventual-Consistency.html) is in order. 

To deal with conflict resolution, the Java client provides the [Resolver<T> interface](http://basho.github.com/riak-java-client/1.0.5/index.html) which allows you to provide code to resolve sibling records returned by Riak. If you do not supply a Resolver the [DefaultResolver](http://basho.github.com/riak-java-client/1.0.5/index.html) is used, which simply throws an exception if siblings are present.

One thing worth noting: In the current Java client it is impossible to do a store operation without a fetch being triggered. Internally a fetch is done, conflicts are resolved via the supplied Resolver object, and the resulting object is then stored. Unfortunately this isn't optimal for the usual case where you're doing a read/modify/write and we will be rectifying this in a future release.   

_(coming soon)_