Execution strategies are a common part of GridGo. It allows choosing different implementations of execution mechanism and can be used in connector, gateways and configurations. The default strategy used in most of GridGo platform is `DefaultExecutionStrategy`, which execute the action in the same thread as the caller. Developers can switch to other strategies as required.

A strategy will have a single method:

```java
public void execute(final @NonNull Runnable runnable);
```

which will execute the `runnable`. There are multiple built-in strategies:

- `DefaultExecutionStrategy`: Execute the action in the same thread as the caller
- `ExecutorExecutionStrategy`: Execute the action in the supplied `ExecutorService`
- `DisruptorExecutionStrategy`: Execute the action in the supplied `Disruptor`
- `RoutingExecutionStrategy`: Execute the action based on the routing policy

Usually the execution flow is:

1. An `ExecutionContext` is created. This will contains some information required for the execution, depending on where it is created.
2. It will be executed using the `ExecutionStrategy`.
3. A `Promise` from the `ExecutionContext` will be returned.
4. Client uses the `Promise` to wait for and act upon the response.

### Execution Strategies in Producer

Execution Strategies in Producer allow developers to configure how they want to send (produce) the messages and how they want to handle the response, separately.

```java
connector.getProducer()
         .produceOn(someExecutionStrategy)
         .invokeCallbackOn(anotherExecutionStrategy);
```

This is allow you to have different strategies for producing and handling. E.g you can have a `ExecutorExecutionStrategy` for producing requests and `DisruptorExecutionStrategy` for handling the response.

### Execution Strategies in Consumer

Execution Strategies in Consumer allow developers to configure how they want to handle incoming messages.

```java
connector.getConsumer()
         .invokeCallbackOn(someExecutionStrategy);
```

Note that this is only applicable if callback is registered using `subscribe()`. If you want to use strategy in case of `asIterable()`, `asStream` or `asObservable()`, you need to do it manually:

```java
connector.getConsumer().asStream()
         .map(...).filter(...)
         .forEach(msg -> strategy.execute(() -> handleMessage(msg)));
```