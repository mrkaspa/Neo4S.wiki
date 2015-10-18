NeoQuery allows you to transform the results that you get from an anorm query:

```scala
val query = s"match (n:user { id: "1"}) return n".stripMargin
val res = Cypher(query).as(get[org.anormcypher.NeoNode]("n") *)
val listRes = NeoQuery.transformI[MyUser](res)
```

You can query a node by it's ID

```scala
NeoQuery.findById[MyUser]("1", Some("user"))
```

You can execute a query and get the result as a List of nodes or List of relationships:

```scala
val query =
    s"""
    match (a:user { id: "${node1.id}"}), (b:user { id: "${node2.id}"}),
    (a)-[c:friendship]->(b) return a, b, c
    """.stripMargin
val fut = NeoQuery.executeQuery[MyUser, MyUser, MyRelSeq](query)
```