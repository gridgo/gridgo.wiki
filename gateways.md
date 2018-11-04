Gateway is a level of abstraction above Connector. It is the bridge between Connector and Handler, make it easier to create event-driven application. Several connectors can be bound to one gateway, after which any message routed to the gateway will be multicasted to the bound connectors.

The complete architecture of gateways is:

![gateway](https://github.com/gridgo/gridgo/blob/master/design/gateway.png)

Gateway comprises of Incoming Sink and Outgoing Sink:

### incoming sink

This sink accepts events from various types of dispatcher, including *consumers*, *timers*, *producer* and *programmatically from handlers*.