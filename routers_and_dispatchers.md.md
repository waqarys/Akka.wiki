# 9 Routers and Dispatchers

![Message Processing](@attachment/Clipboard_2020-09-06-13-52-26.png)
- An Actor processes (at most) one message at a time
- If you want to scale up, you have to use multiple Actors in parallel

## Concurrency and Parallelism 1
- Concurrent Definition : order in which tasks get executed is not defined
  - Concurrency introduces non determinism
  - Concurrent tasks may or may not get executed in parallel
- Concurrent programing is primarily concerned with the complexity that arises due to non-deterinistic control flow
- Parallel programming aims at improving throughput and making control flow deterministic

## Routers
- A router routes messages to destination actors called routees.
- Routees can then process messages in parallel to improve throughput.
- Depending on your needs, different routing strategies can be applied.

### Routing Strategies provided by AKKA
- _RandomRoutingLogic_
- _RoundRobinRoutingLogic_
- _SmallstMailboxRoutingLogic_
- _ConsistentHashingRoutingLogic_
- _BroadcastRoutingLogic_
- _ScatterGatherFirstCompletedRoutingLogic_
- _TailChoppingRoutingLogic_
- To write your own routing strategy, extend `RoutingLogic`:
  - **Attention**: The implementation must be thread-safe!

### Pool Router
![Pool Router](@attachment/Clipboard_2020-09-06-14-44-09.png)
- Pool Routers are a form of routers built into Akka.
- The router creates and supervises a number of routees according to configuration.
- The Router sends messages to the routees according to the configured routing logic.

### Group Router
![Group Router](@attachment/Clipboard_2020-09-06-15-21-54.png)
- Group Routers are another form of routers built into Akka.
- The Router is configured to route to existing actors (routees).
- Routees are supervised by their parents, not the Router.
- The Router sends messages to the routees according to the configured routing logic. 

### Message Delivery
- Message delivery through Router is optimized.
- Messages aren't enqued  into the Router's mailbox.
- Instead, they are deliverd directly to the routees.

### Specially handled Messages
- Every message sent to a router is delivered to one of its routees.
- Yet the following messages are handled in a different way:
  - _PoisonPill_ is not delivered to any of the routee
  - _Kill_ is not delivered to any of the routee
  - The payload of the _Broadcast_ is deliverd to all routees
- QUIZ:
  - What happens to the routees if you send the _PoisonPill_ to a Router?
    - _Pool Router_: Router and routee all killed
    - _Group Router_: Router killed, routees are not killed
  - How can you stop all the actors gracefully, i.e. handling already received messages before stopping ?
    - Use _Broadcast_

### Creating a Router Actor
```scala
context.actorOf(
  Props(new SomeActor).withRouter(FromConfig()),
  "some-actor"
)

context.actorOf(
  RoundRobinPool(4).props(Props(new SomeActor)),
  "some-actor"
)
```
- Router actors must be created programatically
- Wither use _withRouter_ with a _RouterConfig_:
  - _FromConfig_ completely relies on external configuration
  - Other _RouterConfigs_ use a mix of programmatic and external configuration
- Or use _props_ method of a _Pool_ or _Group_ configuration

![Router Configuration](@attachment/Clipboard_2020-09-06-15-59-02.png)

#### Router Configuration Example
```
akka{
  actor{
    deployment{
      /parent-a/router-a {
        router = smallest-mailbox-pool
        nr-of-instances = 4
      }
      /parent-b/router-b {
        router = round-robin-pool
        resizer {
          lower-bound = 1
          upper-bound = 4
        }
      }
    }
  }
}
```

## Dispatchers
- **Dispatcher**: Engine of Akka 
- e.g., externally configured dispatcher
```scala
  context.actorOf(
    Props[SomeActor].withDispatcher("my-dispatcher")
  )
```
- Dispatchers are Akka's engine, they make actors "tick" by 
  - implementing _scala.concurrent.ExecutionContext_ and
  - registering an actor's mailbox for execution
- Dispatchers determine execution time and context and therefore provide the physical capabilities for scaling up
- Each actor system has a dispatcher used as default for all actors, configured as `akka.actor.default-dispatcher`
- You can set an externally configured dispatcher for an actor
- *Dispatchers are in control of the Thread time and Threads*

### Dispatchers provided by Akka
- _Dispatcher_(default): Event-driven dispatcher, sharing threads from a thread pool for its actors
- _PinnedDispatcher_: Dedicates a unique thread for each actor
- _CallingThreadDispatcher_: For testing, runs invocations on the current thread only
- To use your own dispatcher, provide a `MessageDispatcherConfiguration`

### Dispatcher Configuration Example
```
akka{
  actor{
    default-dispatcher{
      fork-join-executor {
        parallelism-min = 4
        parallelism-factor = 2.0
        parallelism-max = 64
      }
      throughput = 5 //default - how many messages a single actor can process before it has to yield the thread to another actor
    }
  }
}
```
- Default dispatcher is good for fast operations
  - Used in case of non-blocking and asynchronous operations
- Long runnng blocking operation should be isolated to its own dispatcher
  - e.g., Data reads, IO's, Http calls