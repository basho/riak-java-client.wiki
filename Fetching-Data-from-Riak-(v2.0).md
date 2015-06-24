_**Note**: This document is for the 2.x Java Client series._

## First, a word or two about Riak, CAP Theorem and eventual consistency.

Unless you're already familiar with CAP Theorem and eventual consistency, taking the time to read through at least [Why Riak](http://docs.basho.com/riak/2.1.1/theory/why-riak/) would be well worth your while. 

It's ok, we'll wait.

Ok! Now that you've read through that and understand that Riak is a system that favors AP with eventual C, this might make some sense to you. 

## Fetching data in Riak with the Java client. 

In Riak data is stored in buckets, and buckets can be grouped further by an optional bucket type. Buckets and bucket types have a number of options and tunable parameters, one of which is whether or not to allow sibling records. If you are using a bucket in the default bucket type, that bucket **won't** allow sibling creation by default. If you are using a bucket in a specific bucket type, that bucket **will** allow sibling creation by default. 
The Riak Java client is built to support both scenarios, you can simply say "fetch the data associated with this key", and by calling [`.getValue()`](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/commands/kv/FetchValue.Response.html#getValue(java.lang.Class)) you can fetch the data associated with the single object.  You can also get all the sibling's values by calling [`.getValues()`](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/commands/kv/FetchValue.Response.html#getValues()) and all the siblings will be returned. 

This of course does not reflect how you must use the client if your application is doing a typical read/modify/write cycle and you have multiple threads or instances of your application causing concurrency. We'll discuss that in the [advanced section](#advanced) below.

With that in mind, the following basic examples show how you can retrieve data from Riak.

[Basic Example #1: Fetch data as a String](#basicexample1)<br>
[Basic Example #2: Fetch JSON data, map to POJO](#basicexample2)<br>
[Basic Example #3: Changing query parameters](#basicexample3)<br>
 
<a name="basicexample1"/>
## Basic Fetch as a String

```java
import com.basho.riak.client.api.RiakClient;
import com.basho.riak.client.api.commands.kv.FetchValue;
import com.basho.riak.client.api.commands.kv.StoreValue;
import com.basho.riak.client.core.query.Location;
import com.basho.riak.client.core.query.Namespace;

import java.net.UnknownHostException;
import java.util.concurrent.ExecutionException;

public class FetchObject {
    public static void main(String [] args) throws UnknownHostException, ExecutionException, InterruptedException {

        RiakClient client = RiakClient.newClient(10017, "127.0.0.1");
        Location location = new Location(new Namespace("TestBucket"),"TestKey");

        FetchValue fv = new FetchValue.Builder(location).build();
        FetchValue.Response response = client.execute(fv);

        // Fetch object as String
        String value = response.getValue(String.class);
        System.out.println(value);

        client.shutdown();
    }
}
```

<a name="basicexample2"/>
## Fetch JSON data, map to POJO

By default, the Riak Java client provides a default Converter (see the [advanced section](#advanced) below for more on this) that will automatically map JSON stored in Riak to a POJO class you provide. 

```java
import com.basho.riak.client.api.RiakClient;
import com.basho.riak.client.api.commands.kv.FetchValue;
import com.basho.riak.client.api.commands.kv.StoreValue;
import com.basho.riak.client.core.query.Location;
import com.basho.riak.client.core.query.Namespace;

import java.net.UnknownHostException;
import java.util.concurrent.ExecutionException;

public class FetchObject {

    // { "foo":"Some String", "bar":"some other string","foobar":5 }
    static class Pojo {
        public String foo;
        public String bar;
        public int foobar;
    }

    public static void main(String [] args) throws UnknownHostException, ExecutionException, InterruptedException {

        RiakClient client = RiakClient.newClient(10017, "127.0.0.1");
        Location location = new Location(new Namespace("TestBucket"), "TestKey");

        FetchValue fv = new FetchValue.Builder(location).build();
        FetchValue.Response response = client.execute(fv);

        // Fetch object as Pojo class (map json to object)
        Pojo myObject = response.getValue(Pojo.class);
        System.out.println(myObject.foo);

        client.shutdown();
    }
}
```
<a name="basicexample3"/>
## Fetch data, changing query parameters for just this request
```java
import com.basho.riak.client.api.RiakClient;
import com.basho.riak.client.api.cap.Quorum;
import com.basho.riak.client.api.commands.kv.StoreValue;
import com.basho.riak.client.core.query.Location;
import com.basho.riak.client.core.query.Namespace;

import java.net.UnknownHostException;
import java.util.concurrent.ExecutionException;
    public static void main(String [] args) throws UnknownHostException, ExecutionException, InterruptedException {

        RiakClient client = RiakClient.newClient(10017, "127.0.0.1");
        Location location = new Location(new Namespace("TestBucket"), "TestKey");

        FetchValue fv = new FetchValue.Builder(location)
                        .withOption(StoreValue.Option.R, Quorum.oneQuorum())
                        .withOption(StoreValue.Option.PR, Quorum.oneQuorum()).build();
        FetchValue.Response response = client.execute(fv);

        // Fetch object as Pojo class (map json to object)
        Pojo myObject = response.getValue(Pojo.class);
        System.out.println(myObject.foo);

        client.shutdown();
    }
}
```

<hr>
<a name="advanced"/>
# The Hard Way
## Eventual Consistency; Resolvers, and Converters

In many environments, you're going to configure your buckets to allow siblings and write the code that deals with them. 

It's worth mentioning here that there's two ways to handle a read/modify/write cycle with the Java client; either doing a fetch, modifying the object, then storing it back to Riak in a separate store operation or encapsulating the entire read/modify/write cycle in the store operation. Note that if you plan to do the former and your own POJO you must include a `byte[]` or `VClock` field annotated with the `@RiakVClock` annotation. This preserves the vector clock in your POJO and is used during the subsequent store operation. For more information on this please see the section on [Storing data in Riak](https://github.com/basho/riak-java-client/wiki/Storing-data-in-riak).

There are two Interfaces you're going to be using:

* [ConflictResolver&lt;T&gt;](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/cap/ConflictResolver.html)<BR>
    This Interface is used to resolve sibling records returned by Riak. (This interface is identical to the one used in the 1.x Java Client series)
* [Converter&lt;T&gt;](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/convert/Converter.html)<br>
    This interface is used to serialize/deserialize data to/from Riak.


Here's the anatomy of making a fetch request with a conflict resolver and a converter.

<a name="figure1"/>
### Figure 1
![Riak fetch](http://dl.dropbox.com/u/74693818/RJC-fetch-v2.png)

There are a few different ways to fetch & use data from Riak, but all of them use the [FetchOperation](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/core/operations/FetchOperation.html) class. The difference is with what `getValue()` method you use, and how you've configured your Conflict Resolvers and Converters.

If you do not provide a ConflictResolver, an instance of [DefaultResolver&lt;T&gt;](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/cap/DefaultResolver.html) is provided. This is actually not really a resolver at all; it throws an exception if siblings are present. If you do not provide a Converter, the [JSONConverter&lt;T&gt;](http://basho.github.io/riak-java-client/2.0.1/com/basho/riak/client/api/convert/JSONConverter.html) is provided. This Converter uses the Jackson JSON library to deserialize your POJO from JSON stored in Riak. For an example of implementing a customer converter that uses a different serialization library, check out [[using a customer converter|Using-a-custom-Converter]]. 

The following example demonstrates the use of these interfaces and your own POJO. These are the same implementations we use for our [[Advanced Examples for storing data in Riak|Storing-data-in-riak (v2.0)#wiki-advanced]] and model a game "leaderboard" system. 

// TODO