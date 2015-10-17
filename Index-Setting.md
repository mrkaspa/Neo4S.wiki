The NeoIndex can create/drop unique index on the database:

```scala
NeoIndex.create("user", "id")
NeoIndex.drop("user", "id")
```

That way you create an uniqueness index for the nodes labeled as :user in the id field