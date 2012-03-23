## Creating or modifying a bucket in Riak
```java
riakClient = RiakFactory.httpClient();

// If the bucket does not exist in Riak, it will be created with the default properties
// when you use the fetchBucket() method.
Bucket myBucket = riakClient.fetchBucket("TestBucket").execute();

// By using the createBucket() method you can specify properties' values. If the bucket
// already exists in Riak the bucket properties will be updated.
Bucket myOtherBucket = riakClient.createBucket("TestBucket").nVal(2).r(1).execute();
```

