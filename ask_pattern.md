# 11 Ask Pattern

# Response Timeout
```scala
pongActor ! PingMessage // Send PingMessage request

override def receive: Receive = {
  case PongMessage => // Todo handle PongMessage response
}
```
- request-response is a frequently used pattern in Akka.
- Quiz: How can you impose a request timeout?

## One- off Actor with scheduled Timeout
```scala
class MyActor extends Actor {
  pongActor ! PingMessage
  context.system.scheduler.scheduleOnce(3 seconds, self, Timeout)

  override def receive: Receive = {
    case pongMessage @ PongMessage => 
      context.parent forward pongMessage
      context.stop(self)
    case Timeout =>
      context.parent ! Failure(TimeoutException)
      context.stop(self)
  }
}
```
- create a one-off child actor and schedule a timeout message to itself
- Either forward the response or send _Failure_ holding a timeout exception
- **Attention**: Don't forget to stop the one-off child actor!

## Interacting with the Actors from the outside
```scala
// this is not inside of an actor

val someActor = system.actorOf(...)

someActor ! SomeRequest(...)

// As this isn't an actor, responses go to dead letters
``` 
- If you send a message to an Actor from the outside,
  - there's no implicit sender and 
  - responses go to dead letters
- Quiz: How can you solve this problem?

## Simply use the Ask Pattern
```scala
val response = pongActor ? PingMessage

response.mapTo[PongMessage] onComplete {
  case Success(...) => ...
  case Failure(...) => ...
}
```
- Instead of _tell(!)_ use _ask(?)_
- ask returns a _Future_ which gets completed with 
  - the response or
  - an `AskTimeoutException`
- For this to work, you
  - have to import `akka.pattern.ask` and 
  - need an implicit `Timeout` and `ExecutionContext` in scope
- Quiz: What's the reason for using _mapTo_ ?
  - response is UnTyped Future

## Combine Ask and PipeTo Patterns
```scala
pongActor ? PingMessage pipeTo self
```
- if you want to send the result of a _Future_ to an actor use _pipeTo_:
  - Either the successful result of the _Future_ or
  - a _Status.Failure_ holding the failure is sent to the given actor
- For this to work, you additionally have to import `akka.pattern.pipe`

## Ask Pattern: Do's and Dont's 
- In non-actor code use _ask_ to interact with actor code
- In actor code only use _ask_ in combination with _pipeTo_
- ***Attention**:
  - In both cases you have to know a timeout
  - Don't ever register callbacks accessing mutable actor state! 