## First, a word or two about Riak, CAP Theorem and eventual consistency.

Unless you're already familiar with CAP Theorem and eventual consistency, taking the time to read through at least [The Riak Fast Track](http://wiki.basho.com/The-Riak-Fast-Track.html) would be well worth your while. 

It's ok, we'll wait.

Ok! Now that you've read through that and understand that Riak is a system that favors AP with eventual C, this might make some sense to you. 

## Storing data in Riak with the Java client. 

In Riak data is stored in buckets. Those buckets have a number of options and tunable parameters, one of which is whether or not to allow sibling records. By default, a bucket does **not** allow sibling creation. The Riak Java client is somewhat built around this in that at the most basic level, you can simply say "store this data using this key" and anything that is currently in Riak referenced by that key will be overwritten. There are, however, some issues with attempting to do that. 

If you have any type of contention where multiple threads or processes are doing read/modify/write operations on those key/values, you are likely to lose writes if the operations interleave. One will overwrite the other. 

With that in mind, the following basic examples illustrate using Riak with the default bucket options and just storing some data. 

[Basic Example #1: Store a String](#basicexample1)<br>
[Basic Example #2: Store a POJO](#basicexample2)<br>
[Basic Example #3: Changing query parameters](#basicexample2)<br>

For a more detailed example of how you would store data in Riak in a real environment, jump down to the [Advanced Examples](#advanced) section. 


<a name="basicexample1"/>
## Basic Store, data is a String

Using the Bucket.store(String, String) method, your String is stored in Riak as bytes representing UTF-8 text

```java
public class App
{
    import com.basho.riak.client.IRiakClient;
    import com.basho.riak.client.IRiakObject;
    import com.basho.riak.client.RiakException;
    import com.basho.riak.client.RiakFactory;
    import com.basho.riak.client.bucket.Bucket;

    public static void main(String[] args) throws RiakException
    {
        String myData = "This is my data";
        riakClient = RiakFactory.httpClient();
        Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();
        myBucket.store("TestKey", myData).execute();
        riakClient.shutdown();
    }
}
```
<a name="basicexample2"/>
## Store POJO (serialized to JSON)
By passing a POJO to the Bucket.store(String, T) method, your POJO is serialized to JSON using the Jackson library and stored in Riak as UTF-8 text.
```java
public class App
{
    class Pojo 
    {
        public String foo;
        public String bar;
        public int foobar;
    }

    import com.basho.riak.client.IRiakClient;
    import com.basho.riak.client.IRiakObject;
    import com.basho.riak.client.RiakException;
    import com.basho.riak.client.RiakFactory;
    import com.basho.riak.client.bucket.Bucket;

    public static void main(String[] args) throws RiakException
    {
        Pojo myPojo = new Pojo();
        myPojo.foo = "My foo data";
        myPojo.bar = "My Bar data";
        myPojo.foobar = 5;

        riakClient = RiakFactory.httpClient();
        Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();
        myBucket.store("TestKey", myPojo).execute();
 
        riakClient.shutdown();
    }
}
```
<a name="basicexample3"/>
## Store data, changing query parameters for just this request
To override the default parameters in the Bucket, you can specify them prior to calling the execute() method. 
```java
public class App
{
    import com.basho.riak.client.IRiakClient;
    import com.basho.riak.client.IRiakObject;
    import com.basho.riak.client.RiakException;
    import com.basho.riak.client.RiakFactory;
    import com.basho.riak.client.bucket.Bucket;
    import com.basho.riak.client.cap.Quora;
    import com.basho.riak.client.operations.StoreObject;

    public static void main(String[] args) throws RiakException
    {
        riakClient = RiakFactory.httpClient();
        Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();
        StoreObject<IRiakObject> storeObject = myBucket.store("TestKey", "TestData");
        storeObject.w(Quora.ONE).pw(Quora.ONE).execute();
        riakClient.shutdown();
    }
}
```
<hr>
<a name="advanced"/>
# The Hard Way
## Eventual Consistency; Resolvers, Mutators, and Converters

In most environments, you're going to configure your buckets to allow siblings and write the code that deals with them. There are three Interfaces you're going to be using:

* [ConflictResolver&lt;T&gt;](http://basho.github.com/riak-java-client/1.0.5/com/basho/riak/client/cap/ConflictResolver.html)<BR>
    This Interface is used to resolve sibling records returned by Riak
* [Mutation&lt;T&gt;](http://basho.github.com/riak-java-client/1.0.5/com/basho/riak/client/cap/Mutation.html)<br>
    This interface is used to modify an object in Riak
* [Converter&lt;T&gt;](http://basho.github.com/riak-java-client/1.0.5/com/basho/riak/client/convert/Converter.html)<br>
    This interface is used to serialize/deserialize data to/from Riak

One thing worth noting is that the current IRiakClient and its various interfaces aren't what you're likely used to if you've used other data stores. The most important difference being: **the only safe way to modify data in Riak is to encapsulate the logic that does so in a Mutation object.** The following diagram outlines the anatomy of the StoreObject:

![StoreObject anatomy](http://dl.dropbox.com/u/74693818/RJC-store.png)

As you can see, there's a bit of complexity here, and a bit of clunkyness especially with the fact that you must pass an instance of your object to the Bucket.store() method even though this will be discarded. Also note that if you've already fetched an object from Riak ... there's not an easy way to simply modify that and then store it without risking losing a write as described in the opening summary at the top of this document. A future version of the Riak Java client is going to change this approach and address these issues.

_(more to come)_