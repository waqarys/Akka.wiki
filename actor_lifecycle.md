#7 Actor Lifecycle

## Starting Actors
`O --- _preStart_---> _Started_`

- Creating an actor automatically starts it
- A started actor is fully operable, i.e. it can handle messages
- You can override the _preStart_ hook 

## Stopping Actors
`O --- _preStart_---> _Started_ ---stop---> _Stopped_ ----postStop----> _Terminated_ `
- An actor can stop itself or be stopped by another actor
- A stopped actor is no longer operable,i.e. it on't process any messages
- You can override the _postStop_ hook, after which th actor is considered terminated and becomes available for garbage collection

## Stopping Actors with the API
```scala
context.stop(self)
context.stop(other)
```
- Both _ActorSystem_ and _ActorContext_ provide a stop method
- Stopping an actor is an asynchronous and recursive operation:
    - The actor finishes processing the current message, if any,
    - suspends message processing
    - stops its children,
    - waits for their termination confirmations and then terminates itself.
- Stopping an actor inevitably stop all its descendants 

# Poison Pill and Kill
```
ref ! PoisonPill
ref ! Kill
```
- _PoisonPill_ and _Kill_ are specially handled messages that get enqueued into an Actor's mailbox and cause the actor to stop when they are handled
- When an actor handles a _PoisonPill_ message it simply calls `context.stop(self())`
- When an actor handles a _Kill_ message it throws an `ActorKilledException`
- Both allow an actor to finish handling all messages placed in their mailbox before the _PoisonPill_  or _Kill_
- These behaviours cannot be overriden by handling the messages yourself. They are often not appropriate when the Actor needs to perform cleanup before shutting down.

## Stopping actors gracefully
`other ! StopMeGracefully // Custom Message`
- If an actor needs to perform certain tasks before stopping, it
    - should advertise a dedicated message for that purpose,
    - handle it as appropriate and 
    - stop itself thereafter

## Death Watch
```
context.watch(other)

case Terminated(other) => //Do Something
```
- An actor can monitor another actor's termination, aka death watch
- On termination the monitoring actor is sent a _Terminated_ message
- If _Terminated_ is not handled, a `DeathPactException` is thrown by default

## Actor Path
![Actor System](images/actor_system.png)
- Within an actor system actors are arranged in hierarchy
- Therefore each actor has a parent
- Each actor has a name which is unique amongst its siblings
- Therefore each actor can be identified by a unique sequence of names

## Actor Path
- to obtain an ActorPath call path on ActorRef
- to get an actor's name call name on ActorPath
```scala
LOCAL : akka://actor-system/user/ParentA/ChildA
REMOTE: akka.tcp://actor-system@host.domain.com:5678/user/ParentA/ChildA
```
