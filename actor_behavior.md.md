# 10 Modifying Actor Behaviour

## Hot Swapping Actor Behaviour
```scala
override def receive: Receive = 
  ready

def ready: Receive = {
  case msg => 
    // Send *Done* to *self* when done
    context.become(busy)
}

def ready: Receive = {
  case Done => context.become(ready)
}
```
- _receive_ defines the initial behaviour
- _become_ lets you swap in a new one
- Idiomatic use case: finite state machine
- Quiz: Which behaviour is used after a restart?
  - `ready`

## Behaviour Stack
```scala
override def receive: Receive = 
  ready

def ready: Receive = {
  case msg => 
    // Send *Done* to *self* when done
    context.become(busy, discardOld = false)
}

def ready: Receive = {
  case Done => context.unbecome()
}
```
- The current behaviour can be popped on to a behaviour stack
- _unbecome_ swaps in the topmost behaviour again
- **Attention**: Make sure you don't create memory leaks

## Stashing away Messages
```scala
def ready: Receive = {
  case msg => 
    // Send *Done* to *self* when done
    context.become(busy)
}

def ready: Receive = {
  case Done => 
    unstashAll()
    context.become(ready)
  case _ =>
    stash()
}
```
- Messages not handled by current behaviour gets lost
- What if a later behaviour could potentially handle these?
- Mix in _Stash_ and use _stash_ and _unstashAll_ to retain unhandled messages
- **Attention**: Akka will automatically use a dequeue based mailbox

## Bounded and unbounded Stash
- `akka.actor.default-mailbox.stash-capacity` defines the capacity of the stash
- It's default is `-1`, i.e. the stash is unbounded
- Mix in _UnboundedStash_ to enforce an unbounded stash