## HTTP or PB Client with default settings

    import com.basho.riak.client.IRiakClient;
    import com.basho.riak.client.RiakFactory;    

    IRiakClient myHttpClient = RiakFactory.httpClient();
    IRiakClient myPbClient = RiakFactory.pbcClient();

## HTTP or PB client with supplied configuration

    import com.basho.riak.client.IRiakClient;
    import com.basho.riak.client.RiakFactory; 
    import com.basho.riak.client.raw.http.HTTPClientConfig;
    import com.basho.riak.client.raw.pbc.PBClientConfig;

    // See Javadoc for HTTPClientConfig.Builder for all options
    HTTPClientConfig cc = HTTPClientConfig.Builder().withPort(8088).withMaxConnections(20).build();
    IRiakClient myHttpClient = RiakFactory.newClient(cc);

    // see Javadoc for PBClientConfig.Builder for all options
    PBClientConfig pbcc = PBClientConfig.Builder().withConnectionTimeoutMillis(30000).withHost("192.168.1.22").build();
    IRiakClient myPbClient = RiakFactory.newClient(pbcc);

## HTTP or PB cluster client

    import com.basho.riak.client.IRiakClient;
    import com.basho.riak.client.RiakFactory; 
    import com.basho.riak.client.raw.http.HTTPClusterConfig;
    import com.basho.riak.client.raw.pbc.PBClusterConfig;

    int maxConnections = 50;

    HTTPClusterConfig myHttpClusterConfig = new HTTPClusterConfig(maxConnections);
    // See example above for client config options
    HTTPClientConfig myHttpClientConfig = HTTPClientConfig.defaults();
    myHttpClusterConfig.addHosts(myHttpClientConfig, "192.168.1.10:8098","192.168.1.11:8098","192.168.1.12:8098");
    IRiakClient myHttpClient = RiakFactory.newClient(myHttpClusterConfig);

    PBClusterConfig myPbClusterConfig = new PBClusterConfig(maxConnections);
    // See above examples for client config options.
    PBClientConfig myPbClientConfig = PBClientConfig.defaults();
    myPbClusterConfig.addHosts(myHttpClientConfig, "192.168.1.10","192.168.1.11","192.168.1.12");
    IRiakClient myPbClient = RiakFactory.newClient(myPbClusterConfig);