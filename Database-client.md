Similar to the redis client, we provide a wrapper around r2dbc to make the integration a bit cleaner with the rest of the framework. Config and access is very similar to the redis side.

```
database:
  primary:
    driver: postgres
    hostname: localhost
    port: 5379
    database: test
    otherOptions:
      someSpecificOption: testValue
```
You will have to add the appropriate r2dbc drive in your own dependency list as we don't include any of them, as there are many possibilities and we don't want to bloat our own jars or dependency graph.

Accessing the wrapper containers is done similar to the redis container:
```
class MyClass(dbContainer: DbContainer) {
  private val dbClient = dbContainer.clients.get("primary")
}
```

The full list of config we support can be [seen here.](https://github.com/AngerM/ag_server/blob/main/database/src/main/kotlin/dev/angerm/ag_server/database/DatabaseSpec.kt)

As you can see we allow the generic `otherOptions` for config that may be driver specific.