A Relationship must inherit from the class Rel[A,B]:

```scala
case class MyRel(from: MyUser, to: MyUser, enabled: Boolean) extends Rel[MyUser, MyUser]
```

For persisting this class we need to create and make implicit a Mapper and a NeoRel for the class: