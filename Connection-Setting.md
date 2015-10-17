You have to create a connection to the database that will be injected via implicit to the persistence methods.

```scala
implicit val connection = Neo4jREST("localhost", 7474, "/db/data/", "neo4j", "password")
```