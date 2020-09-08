# 4 Actor State

# Actor Context
```scala
trait Actor {
  implicit val context: ActorContext = ...
}
```

- Each Actor has implicit _ActorContext_
- This provides contextual information and operations:
    - Access to self and current sender
    - Access to parent and children
    - Create child actors and stop actors
    - Death watch, change behavior, etc.

## Forwarding Messages
```scala
abstract class ActorRef {
  def forward(message: Any)(implicit context: ActorContext) = ...
}
```
- _forward_ sends a message passing along the sender from the ActorContext
- This way you can make an actor you are sending a message to respond to the actor
    you received the current message from
- Quiz: Why can you call forward from within an Actor?
    Ams: implicit context is available
    
## Child Actors
```scala
class CoffeeHouse extends Actor {
  val guest = createGuest()
  
  def createGuest(): ActorRef = context.actorOf(Guest.props)
}
``` 
- to create child actors call `ActorContext.actorOf` 

## Actor Selections(Looking up Actors)
```scala
context.actorSelection("/user/coffee-house")
context.actorSelection("../sibling")
context.actorSelection("/user/coffee-house/*")
```
- The ActorSelection you get back -
    - is a logical view of the section of the actor tree
    - is unverified, i.e., messages might end up in _deadLetters_
    - is less performent when it comes to messaging, but the actor hierarchy has to be traversed
    - can't be used for death watch 

```scala
val sibling = context.actorSelection("../sibling")
sibling ! Identity(1)

override def receive: Receive = {
  case ActorIdentity(1, Some(actorRef)) => //Lookup successful
  case ACtorIdentity(1, None) 		  => //Lookup failed
}
```
- To obtain an actor reference send _Identity_ to ActorSelection
- For a successful lookup the _ActorIdentity_ response contains an ActorRef
- _Identity_ is treated specially: If the lookup fails, you still get a response

## Actor State
```scala
class Counter(offset: Int) extends Actor ...
system.actorOF(Props(new Counter(0)))
```
- actors can have both mutable and immutable state
- parameters are a tpical example for immutable state
- To create actors with parameters you have to use the Props factory method taking  a by-name argument

## Mutable Actor State
```scala
class Counter(offset: Int) extends Actor {
  private var count = offset
	
  override def receive: Receive = {
	case _ => count += 1
  }
}
```
- Mutable actor state can be used in a single thread illusion
