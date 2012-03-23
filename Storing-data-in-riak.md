## Basic Store, data is a String

```java
import com.basho.riak.client.IRiakClient;
import com.basho.riak.client.IRiakObject;
import com.basho.riak.client.RiakException;
import com.basho.riak.client.RiakFactory;
import com.basho.riak.client.bucket.Bucket;

String myData = "This is my data";
riakClient = RiakFactory.httpClient();
Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();
myObject = myBucket.store("TestKey", myData).execute();
```

## Store POJO (serialized to JSON)

```java
class Pojo {
    public String foo;
    public String bar;
    public int foobar;
}

import com.basho.riak.client.IRiakClient;
import com.basho.riak.client.IRiakObject;
import com.basho.riak.client.RiakException;
import com.basho.riak.client.RiakFactory;
import com.basho.riak.client.bucket.Bucket;

Pojo myPojo = new Pojo();
myPojo.foo = "My foo data";
myPojo.bar = "My Bar data";
myPojo.foobar = 5;

riakClient = RiakFactory.httpClient();
Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();
myBucket.store("TestKey", myPojo).execute();
```
## Store data, changing query parameters for just this request
```java
import com.basho.riak.client.IRiakClient;
import com.basho.riak.client.IRiakObject;
import com.basho.riak.client.RiakException;
import com.basho.riak.client.RiakFactory;
import com.basho.riak.client.bucket.Bucket;
import com.basho.riak.client.cap.Quora;
import com.basho.riak.client.operations.StoreObject;

riakClient = RiakFactory.httpClient();
Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();
StoreObject<IRiakObject> storeObject = myBucket.store("TestKey", "TestData");
storeObject.w(Quora.ONE).pw(Quora.ONE).execute();
```