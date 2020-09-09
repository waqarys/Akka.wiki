# 5 Scheduling Message

## Scheduled delivery of messages
- The `Akka Scheduler` service
- The `akka.actor.Timers` trait

## Scheduler Service
```scala
import context.dispathcher
import scala.concurrent.duration._

context.system.scheduler.scheduleOnce(
  2 seconds,
  self,
  CoffeeFinished
)
```
- The actor system offers a _scheduler_:
  - You can run a task or send a message to an Actor
  - This can be scheduled once or periodically
- You need an implicit `ExecutionContext`, eg., an actors _dispatcher_
- The duration DSL can also used in the configuration file

## Timers Trait
```scala
import akka.actor.Timers
import scala.concurrent.duration._

class Guest extends Actor with ActorLogging with Timers {
  timers.startSingleTimer(
    "coffee-finished",
    CoffeeFinished,
    2 seconds
  )
}
```
- Mix in `akka.actor.Timers` timer trait which will give you access to the `timers` field
- Use methods `timers.startSingle` or `timers.startPeriodicTimer` to schedule events
- Name the timer by passing a key(type Any) as the first argument
- Cancel a timer by calling `timers.cancel(key)` 
- **Limitations:** Only sends messages to the current actor

## Scheduler Service vs Timers
- `Timers` are bound to the lifecycle of an actor that owns it and thus are cancelled automatically when the actor is restarted or stopped.
   As a consequence the risk is eliminated of having:
     - _'zombie'_ timer events in case of stopping an actor
     - Doubling of timed events in case of restarting an actor
- Timers guarantee that a message from a cancelled timer, will not be received by the actor, even though
  the message might already be enqueued in the mailbox when cancelled is called.
- The `Scheduler Service` is bit more generic as it supports sending timed events to other actors
- **Recommendation**: When scheduling periodic or single messages in an actor to itself, use the Actor Timers instead of using the Scheduler directly
  