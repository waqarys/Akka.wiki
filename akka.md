# 1 AKKA

<p>Akka is a toolkit and runtime for building highly concurrent, distributed, and fault-tolerant
message-driven applications on the JVM. 
</p>

- Akka assumes everything is distributed
- Akka works locally by optimizing

## Akka is Reactive
![Akka Reactive](images/akka-reactive.png)
- Responsive: System responds in a timely manner
- Resilient: System stays responsive in face of failure
- Elastic: System stays responsive under varying load
- Message Driven: System foundation for elastic, resilient and responsiveness

## The Actor Model
- Akka
    - processing -> behaviour
    - storage -> state
    - communication -> message
- When an actor handles a message, it can 
    - create new Actors
    - send messages to other actors
    - change the behaviour for handling the next message
