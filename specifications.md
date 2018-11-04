## gridgo specifications

GridGo is a framework aimed at creating microservices more easily. It provides event-driven programming, abstract I/O gateways and multi-source and hot-reload configuration.

### configurations

### gateways and connectors

Gateways and connectors are the I/O layer of GridGo. Connectors abstract the actual I/O connection using endpoints similar to [Apache Camel](https://github.com/apache/camel). Connectors consist of producer and consumer.

Gateway is another level of abstraction above Connector. It is the bridge between Connector and Handler, make it easier to create event-driven application. Several connectors can be bound to one gateway, after which any message routed to the gateway will be multicasted to the bound connectors.

More information on gateway and connector can be found in their own article: [connectors](connectors) and [gateways](gateways).

### event-driven