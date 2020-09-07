# 2 Actors

## Actor Systems
- Actor system -> many actors
- Actor -> hierarchy
	- delegate tasks to child actors
	- child actors are supervised and delegate failure back to parent
- Actor Systems :
  	- Factory : actorOf
  	- Dispatchers and Thread pools: heavyweight
  	- Scheduling: scheduler
  	- Configuration: settings.config
  	- Publish-Subscribe: eventStream -> logging, unhandled messages, dead letters

![Actor Anatomy](images/actor_anatomy.png)

## Creating Actor System
```scala
val system = ActorSystem("coffee-house-system")

system.terminate()
```
- An actor system is heavyweight, don't forget to terminate it.

## Anatomy of Actor
![Actor Anatomy II](images/actor_anatomy_2.png)
- Mailbox		: ActorRef enqueus incoming message to mailbox
  - One message at a time is passed to the Actor
  - Single thread illusion  		
- Dispatcher	: Schedules message processing

## Implementing an Actor
```scala
import com.typesafe.training.coffhouse._

import akka.actor.{Actor, ActorLogging}

class CoffeeHouse extends Actor with ActorLogging {
  override def receive: Receive = {
    case _ => log.info("Coffee Brewing")
  }
}
```
- Actors has Behaviour:
- Behaviour -> partial function: PatialFunction[Any, Unit]
	- Receive is a type alias defined in the ACtor trait
- receive method returns the actors initial behavior
	- Messages are not handled by receive, but by it's return value
	- behaviour can be changed at runtime

## Unhandled Message:
```scala
def unhandled(message: Any): Unit = ...
```
- By default:
	- unhandledMessage event is published to the event stream
	- or a DeathPactException is thrown for an unhandled _Terminated_ message
- Log unhandled message: `akka.actor.debug.unhandled = on`

## Creating an Actor
```scala
protected def createCoffeeHouse(): ActorRef = system.acotOf(CoffeeHouse.props, "coffee-house")
```
- Props - configure an Actor
- to create actor call actorOf method of ActorRefFactory
	- prevents accessing actor directly
	- optional name must not be empty or start with `$`

## Props Factories
```scala
//companion object in actor being created
object CoffeeHouse{
	def props: Props = Props(new CoffeeHouse)
}
```

## Creating a Top Level actor:
```scala
val coffeHouse = createCoffeeHouse()
def createCoffeeHouse(): ActorRef = system.acotOf(CoffeeHouse.props, "coffee-house")
```
- Creating an Actor is an Asynchronous operation

# Configuration
```
akka{
  actor{
    debug{
      lifecycle = on
      unhandled = on
    }
  }
}
```

## Logging Configuration
```
akka {
  loggers = [akka.event.slf4j.Slf4jLogger]
  loglevel = debug
  logging-filter = "akka.event.slf4j.Slf4jLoggingFilter"
}
```