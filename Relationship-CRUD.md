A Relationship must inherit from the class Rel[A,B]:

```scala
case class MyRel(from: MyUser, to: MyUser, enabled: Boolean) extends Rel[MyUser, MyUser]
```