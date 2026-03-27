# What is RabbitMQ?
RabbitMQ is an open-source message broker software that enables different applications or services to communicate asynchronously by sending and receiving messages. It’s based on the Advanced Message Queuing Protocol (AMQP) but supports others as well.
- It decouples your systems by acting as a middleman.
- Enables asynchronous processing.
- Improves scalability, fault tolerance, and reliability.
- Supports multiple messaging patterns like pub/sub, work queues, RPC, etc.
- we should acknowldge the message.

Core Concepts in RabbitMQ
1. Producer: A producer is an application or service that sends messages to RabbitMQ.
2. Consumer A consumer is an application or service that receives messages from RabbitMQ.
3. Queue: A queue is a buffer that stores messages.
- Messages are stored until they are consumed.
- Queues are FIFO (First-In-First-Out).
- You send messages to an exchange, but they are delivered to queues.
- Each message goes to one queue (unless multiple bindings exist).

Example: Queue name: order_processing_queue.This queue might store all order messages waiting to be processed.
4.Exchange
- An exchange receives messages from producers and routes them to queues.
- Exchanges don't store messages, they just route them.
- Types of exchanges:
    - Fanout Exchange: routes messages to all bound queues (ignores routing keys).
    - Direct Exchange: routes messages to queues based on an exact matching routing key.
    - Topic Exchange: Routes messages to queues based on pattern matching of the routing key using wildcards.
      - matches exactly one word.# matches zero or more words
      - binding key: weather.us.ny.#	 | Messages Received: weather.us.ny.temp.high, weather.us.ny.rain.heavy.The # wildcard matches all words after weather.us.ny., so this queue gets all weather alerts for New York.
      - binding key: weather.us.*.temp.* | Message Received: weather.us.ny.temp.high, weather.us.ca.temp.low. The * wildcard matches a single word. This queue gets any weather alert for the US where the third and fifth words are temp and any word, respectively.
      - binding key: weather.#.temp.high | Message Received: weather.us.ny.temp.high.This queue gets any high-temperature alert, regardless of the country or state.
    - Headers Exchange: routes based on message header attributes.
    - Default Exchange(Nameless exchange): we give queue name as routing key

5. Routing Key
- A routing key is a string attached to a message by the producer.
- The exchange uses the routing key to decide which queue(s) to deliver the message to.
- How routing key is interpreted depends on exchange type.
6. Binding
- A binding defines the relationship between an exchange and a queue.
- It tells the exchange how to route messages to the queue, often using the routing key.