The eMongo project provides an OSGi service model for MongoDB. Thin wrappers are created on top of the MongoDB driver and registered as OSGi services with metatype. If you combine this with the [Apache Fexlx Web Console](http://felix.apache.org/site/apache-felix-web-console.html), building and configuring servers using this environment is greatly simplified. 

Mongo Client Provider Service
-----------------------------

This OSGi service provides access to a configured MongoDB driver. While you may use this service directly, you will probably use the MongoDatabaseProvider service in most cases. The client provider service requires a configuration through the ConfigurationAdmin service. Metatype is provided for configuration by a UI such as the Apache Felix Web Console. Most of the configuration properties correspond to the attributes of MongoClientOptions in the MongoDB driver.

**eMongo Specific Service Properties**
* uri - the URI of the MongoDB database in the form: mongodb://host[:port] - use a CSV of URIs for a replica set
* client_id - the unique ID of the client determined by the end user and used to pair the database provider

**MongoClientOptions Service Properties**
* description
* connectionsPerHost
* threadsAllowedToBlockForConnectionMultiplier
* maxWaitTime
* connectTimeout
* socketTimeout
* socketKeepAlive
* autoConnectRetry
* maxAutoConnectRetryTime
* continueOnInsertError
* w
* wtimeout
* fsync
* j

Mongo Database Provider Service
---------------------

This OSGi service provides access to a configured MongoDB database. The database provider service requires a configuration through the ConfigurationAdmin service. Metatype is provided for configuration by a UI such as the Apache Felix Web Console.

**Configuration Properties**
* MongoClientProvider.target - the target filter used to bind to the client service in the form: (client_id=<client_id_of_client_service>)
* alias - the unique alias typically used as a target filter by clients
* database - the name of the MongoDB database
* user - optional user id for authenticating to the MongoDB database
* password - optional password for authenticating to the MongoDB database

Mongo ID Factory Service
------------------------

Configuration
-------------

Example Client
--------------

```java
@Component
public class MyComponent
{
  private volatile MongoDatabaseProvider mongoDatabaseProvider;

  @Activate
  public void activate()
  {
    DB database = mongoDatabaseProvider.getDB();
    DBCollection collection = database.getCollection("items");
    ...
  }

  @Reference(unbind = "-", target = "(alias=primary)")
  public void bindMongoDatabaseProvider(MongoDatabaseProvider mongoDatabaseProvider)
  {
    this.mongoDatabaseProvider = mongoDatabaseProvider;
  }
}
```

MongoDB JUnit Testing
---------------------