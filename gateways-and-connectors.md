Gateways and connectors are the I/O layer of GridGo. 

### connector

Connectors abstract the actual I/O connection using endpoints similar to Apache Camel. A connector can be created using an Endpoint, which is a URL with a predefined format. Generally the format of an endpoint will be:
<protocol>://<name>?<param1>=<value1>&<param2>=<value2>...

GridGo will initially support the following protocol:

- HTTP & HTTPS
- Kafka
- ZeroMQ
- nanomsg
- WebSocket

The endpoint syntax and parameters can be found at gridgo/gridgo-connectors

A connector will generally consist of producer and consumer, but that's not always the case. An example is HTTP, which only supports producer.

**Connector producer**

A connector producer will send messages to its respective endpoint. Their are 2 main API exposed by the producer:
- `send(boolean waitForAck)`: a fire-and-forget communication. Messages are sent and discarded, no response will be provided.
- `call()`: a RPC communication. Messages are sent and response will be provided. The actual implementations for each connector will be different, but all operations will be asynchronous. E.g: HTTP messages will be sent with Executor (HttpAsyncClient), while queue-based messages will be handled with request-reply pattern.

**Connector consumer**

A consumer will listen for anything generating from the endpoint and emits corresponding event. Its API will rely on the event handling mechanism from gridgo/gridgo-commons.

**Messages correlation**

Sometimes the producer and consumer must be coordinated with each other, e.g in case of WebSocket. If that's the case, they might want to share a `correlationId` field in message header.

### gateway

Gateway is another level of abstraction above Connector. It is the bridge between Connector and Handler, make it easier to create event-driven application. Several connectors can be bound to one gateway, after which any message routed to the gateway will be multicasted to the bound connectors.