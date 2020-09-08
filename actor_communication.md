# 3 Actor Communication

## Including the Sender
```scala
trait ScalaActorRef {
  def !(msg: Any)(implicit sender: ActorRef = Actor.noSender): Unit
}
```
- Using _!_ implicitly includes thee sender

## Using the sender
```scala
class CoffeeHouse extends Actor {
  override def receive: Receive = {
    case _ => sender() ! "Welcome to coffee house!"
  }
}
```