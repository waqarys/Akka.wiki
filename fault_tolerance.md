# 8 Fault Tolerance

## Failure in Akka
- Akka deals with failure at the level of individual actor
- An actor fails when it throws an exception (NonFatal throwable)
- Failure can occur:
    - During message processing
    - during initialization
    - within a lifecycle hook, e.g., _preStart_
    
## Fault Tolerance
```scala
class SomeActor extends Actor {
  override val supervisorStrategy: SupervisorStrategy = ...
}
```
- Akka's fault tolerance is implemented through **parentalSupervision**
    - If an actor fails, its message processing is suspended
    - Its children are suspended recursively - i.e. all descendants
    - Its parent has to handle the failure.
- Each actor has a supervisor strategy for handling failure of child actors
    - There is a default supervisor strategy at place
    - In most cases a _val_ should be used to override _supervisorStrategy_
 
## Supervisor Strategies
- Akka ships with two highly configurable supervisor strategy:
    - `OneForOneStrategy`: Only the faulty child is affected when it fails
    - `AllForOneStrategy`: All children are affected when one child fails
- Both are configured with a _Decider_:
    - _type Decider_ =  _PartialFunction[Throwable, Directive]_
    - A decider maps specific failure to one of the possible directives
    - If not defined for some failure, the supervisor itself is considered faulty

## Supervisor Strategy Directives
- _Resume_: Simply resumes message processing
- _Restart_:
    - Transparently replace affected actors with new instances
    - Then resume message processing
- _Stop_: Stop affected actors
- _Escalate_: Delegate the decision to the supervisor's parent 

## Restarting vs Resuming
- Like stopping restarting and resuming are recursive operations
- In both cases, no messages gets lost, except for the "faulty" message, if any
- Resuming simply resumes message processing for the faulty actor and its descendants:
    - The actor state remains unchanged
    - Use _Resume_ if the state is still considered valid
- Restarting transparently replaces the affected actors with new instances:
    - Actor state and behaviour get reinitialzed 
    - Use _Restart_  if the state is considered corrupted because of the failure
    - By default all the children get stopped
    - Any children that don't get stopped get restarted
   
## Fine tune Restarting
```
override val supervisorStrategy: SupervisorStrategy = 
OneForOneStrategy(maxNrOfRetries = 1){
    ...
}
```
- maxNrOfRetries limits the no of possible restarts
- A negative no, which is the default means no limit
- if an actor can't be restarted within the limit , it gets stopped
```scala
override val supervisorStrategy: SupervisorStrategy = 
OneForOneStrategy(maxNrOfRetries = 1, withinTimeRange = 1 minute){
    ...
}
```
- if a window has passed without reaching the retry limit, retry counting begins again for the next window
- dafault withinTimeRange is Duration.Inf

## Default Supervisor Strategy:
- If you don't override _supervisorStrategy_, a OneForOneStrategy with the following decider is used by default:
Decider = PartialFunction[Throwable, Directive]:
	- ActorInitializationException -> Stop
	- ActorKilledException -> Stop
	- DeathPactExceptions -> Stop
	- Other Exceptions -> Restart
	- Other Throwables -> Escalates to parent 
	
## Self Healing
- Failure could easily stop a system from working properly e.eg., because messages or actor starte gets lost
- Therefore it is essential to build a **self healing** system:
    - If the supervisor has enough information, it can reconstruct all state and resend all messages
    - If not, we need other ways to heal // TODO
    
## Actor Lifecycle
![Actor Lifecycle](images/actor_lifecycle.png)

## Restart Hooks
```
def preRestart(reason: Throwable, message: Option[Any]): Unit = ...
def postRestart(reason: Throwable): Unit = ...
```
- By default _preRestart_ stops any children, then calls _postStop_
- By default _postRestart_ calls _preStart_