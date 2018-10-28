Gateways and connectors are the I/O layer of GridGo. 

### connector

Connectors abstract the actual I/O connection using endpoints similar to Apache Camel. A connector can be created using an URI with a predefined format. Generally the format of the URI will be:
`<protocol>://<name>?<param1>=<value1>&<param2>=<value2>...`

GridGo will initially support the following protocol:

- HTTP & HTTPS
- Kafka
- ZeroMQ
- nanomsg
- WebSocket

The endpoint syntax and parameters can be found at gridgo/gridgo-connectors. To resolve an endpoint, we need a `ConnectorResolver`, which create a particular connector with the provided endpoint. Or the connector can also be created manually like any Java objects. Regardless of how connector is created, it must satisfied the following constraints:
- It must take a key-value configuration
- It must be annotated with `@UriEndpoint`
- It must implement GridGo `ComponentLifecycle` interface
- It must provide method to consume and produce messages (more details below)

A connector will generally consist of producer and consumer, but that's not always the case. An example is HTTP, which only supports producer because HTTP endpoint (producer) and HTTP engine (consumer) are two completely different things.

**Connector producer**

A connector producer will send messages to its respective endpoint. Their are 2 main API exposed by the producer:
- `send(boolean waitForAck)`: a fire-and-forget communication. Messages are sent and discarded, no response will be provided.
- `call()`: a RPC communication. Messages are sent and response will be provided. The actual implementations for each connector will be different, but all operations will be asynchronous. E.g: HTTP messages will be sent with Executor (HttpAsyncClient), while queue-based messages will be handled with request-reply pattern.

To make sure all operations are asynchronous, both API will return a `Promise` (even for fire-and-forget with `waitForAck=false`, in that case it will return a SimplePromise will `null` response).

**Connector consumer**

A consumer will listen for anything generating from the endpoint and emits corresponding event. Each consumer can be thought of as observable bounded/unbounded event stream. Stream can be merged, filtered, mapped or converted to another stream. Since ReactiveX is quite common, we will use RxJava for consumer. All consumers must implement the `Publisher` interface (or a `getPublisher()` method), which we can `subscribe` on it. It's also easier to integrate with Stream processing framework like Flink.

**Messages correlation**

Sometimes the producer and consumer must be coordinated with each other, e.g in case of WebSocket. If that's the case, they might want to share a `correlationId` field in message header.

**Using connectors**

API for creating and using connectors should be both flexible and simple.

We can create the connectors using `ConnectorFactory`

```java
var connector = ConnectorFactory.createConnector("kafka://mytopic?brokers=127.0.0.1:1234");
```

By default, it will use `ClasspathConnectorResolver` to resolve the connector. Developer can optionally pass a `ConnectorResolver`:

```java
var connector = ConnectorFactory.createConnector("kafka://mytopic?brokers=127.0.0.1:1234", new MyConnectorResolver());
```

After the connector is created, it needs to start

```java
// start the connector
connector.start();

// or start only the producer/consumer
connector.startProducer();
connector.startConsumer();
```

All start methods are threadsafe, usually through the use of Atomic variables. After the connector is started, producer and consumer can be accessed using getter methods.

```java
// send the message in fire-and-forget mode
connector.getProducer().send(message);

// send the message in rpc mode
connector.getProducer().call(message)
         .done(result -> System.out.println("finished"))
         .fail(ex -> System.out.println("failed"))
         .always((result, ex) -> System.out.println("completed"));

```

By default, producer callback will be invoked in the same thread as the producer thread. Developer can also specify the producer and callback execution strategy separately.

```java
connector.getProducer()
         .produceOn(someExecutionStrategy)
         .invokeCallbackOn(anotherExecutionStrategy);
```

More about execution strategies can be found [here](execution-strategies)

Like producer, consumer is also accessible via getter

```java
// directly subscribe the event
connector.getConsumer().subscribe(msg -> System.out.println("new message!"));

// handle incoming messages using Observable from RxJava
connector.getConsumer().asObservable()
         .subscribe(msg -> System.out.println("new message!"));

// handle incoming messages using Iterable
// note that this for-each is potentially unbounded, that means it can be an infinite loop
for (Message msg : connector.getConsumer().asIterable()) {
    System.out.println("new message!");
}

// handle incoming messages using Stream
connector.getConsumer().asStream(false) // boolean parameter indicates whether using parallel or sequential stream
         .map(...)
         .filter(...)
         .forEach(...);
```

When you are done with the connector, you can close it

```java
connector.stop();
```

### gateway

Gateway is another level of abstraction above Connector. It is the bridge between Connector and Handler, make it easier to create event-driven application. Several connectors can be bound to one gateway, after which any message routed to the gateway will be multicasted to the bound connectors.