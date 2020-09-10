# 6 Testing Actors

# Testing Actors is different
- Two properties of the actor model complicate testing:
    - Actors can only be accessed through their actor references
    - Multi-threaded messaging is non-deterministic
- Akka provides the `akka-testkit` module addressing both issues

## Akka testing styles
- Unit Testing
    - Isolated pieces of code
    - Bypassing the actor model
    - Single-threaded illusion
    - Deterministic messaging
- Integration testing:
    - Actor interactions
    - Multi-threaded scheduling
    - Non-deterministic messaging 
    
## Scala Test Quick reference
```scala
class CalculatorSpec extends WordSpec with Matchers {
  "Calling divide" should {
    "calculate the correct result" in {
      divide(4,2) shouldEqual 2
    }
    "throw an ArithmeticException for division by 0" in {
      an[ArithmeticException] should be thrownBy divide(4,0) 
    } 
  }
}
```
- extend from the WordSpec and mix in Matchers
- Describe the subject under test followed by should
- Describe each test followed by in
- Use matchers to implement the tests

# Synchronous Unit Testing
```scala
val counter = TestActorRef(new Counter)
val counterActor = counter.underlyingActor
counter ! Tick
counterActor.count shouldEqual 1
```
- `TestActorRef` enables white-box testing of individual actors
    - Get a reference to underlying actors
    - Directly invoke the actor's initial behavior
- In addition you get synchronous messaging
- To create a _TestActorRef_ you need an implicit ActorSystem
- **Attention:** Don't overuse _TestActorRef!_

# Asynchronous Integration Testing
```scala
"Sendng PingMessage to to PongActor" should {
	"result in sending a PongMessage response" in {
		val pingActor = TestProbe()
		val pongActor = system.actorOf(Props(new PongActor(pingActor.ref)))
		pongActor ! PingMessage
		pingActor.expectMsg(PongMessage)
	}
}
```
- TestProbe can be used to mock actors
- Inspect message flows using one of many built-in-assertions, e.g.: 
    - expectMsg
    - expectNoMsg