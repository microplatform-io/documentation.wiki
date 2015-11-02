##### Microservices
+ [Microservice that doesn't send a response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-doesnt-send-a-response)
+ [Microservice that sends a single response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-sends-a-single-response)
+ [Microservice that can send more then one response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-can-send-more-then-one-response)
+ [Microservice that can receive sub requests](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-can-receive-sub-requests)
+ [Microservice that only emits events to clients](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-only-emits-events-to-clients)
+ [Microservice that only emits requests to clients and can receive a response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-only-emits-requests-to-clients-and-can-receive-a-response)
+ [Override the context and payload the client sends to the microservice](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#override-the-context-and-payload-the-client-sends-to-the-microservice)

##### Client
+ [Send a request to a client that doesn't return a response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#send-a-request-to-a-client-that-doesnt-return-a-response)
+ [Send a request to a client that returns a single response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#send-a-request-to-a-client-that-returns-a-single-response)
+ [Send a request to a client that can send more then one response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#send-a-request-to-a-client-that-can-send-more-then-one-response)
+ [Send a request to a client that can receive sub requests](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#send-a-request-to-a-client-that-can-receive-sub-requests)


***


#### Microservice that doesn't send a response

```javascript
microservice {

  description "Create a widget"
  uri "microservice:///example/v1/create/widget"

}
```

#### Microservice that sends a single response

```javascript
microservice {

  description "Get a widget"
  uri "microservice:///example/v1/get/widget"

  response {
    description "Successfully received a widget back"
    uri "resource:///example/reply/widget-instance"
  }

}
```

#### Microservice that can send more then one response

```javascript
microservice {

  description "Get a widget"
  uri "microservice:///example/v1/get/widget"

  response {
    description "Successfully received a widget back"
    uri "resource:///example/reply/widget-instance"
  }

  response {
    description "Failed to get a widget"
    uri "resource:///example/reply/error"
  }

}
```

#### Microservice that can receive sub requests

```javascript
microservice {

  description "Get a widget"
  uri "microservice:///example/v1/get/widget"

  request {
    description "Abort getting the original widget and get a different one"
    uri "resource:///example/get/widget"
  }

  response {
    description "Successfully received a widget back"
    uri "resource:///example/reply/widget-instance"
  }

  response {
    description "Failed to get a widget"
    uri "resource:///example/reply/error"
  }

}
```

#### Microservice that only emits events to clients

```javascript
microservice {
```

#### Microservice that only emits requests to clients and can receive a response

```javascript
microservice {
```

#### Override the context and payload the client sends to the microservice

```javascript
microservice {

  description "Get a widget"
  uri "microservice:///example/v1/get/widget"
  context {
    package "example"
    object "new-context"
  }
  payload {
    package "example"
    object "widget-lookup"
  }

  response {
    description "Successfully received a widget back"
    uri "resource:///example/reply/widget-instance"
  }

  response {
    description "Failed to get a widget"
    uri "resource:///example/reply/error"
  }

}
```

#### Send a request to a client that doesn't return a response

```javascript
client {

  description "A new widget was received"
  uri "client:///example/v1/new/widget"

}
```

#### Send a request to a client that returns a single response

```javascript
client {

  description "A new widget was received"
  uri "client:///example/v1/new/widget"

  response {
    description "Confirm the widget was received"
    uri "resource:///example/received/widget"
  }

}
```

#### Send a request to a client that can send more then one response

```javascript
client {

  description "A new widget was received"
  uri "client:///example/v1/new/widget"

  response {
    description "Confirm the widget was received"
    uri "resource:///example/received/widget"
  }

  response {
    description "Reply with an error"
    uri "resource:///example/reply/error"
  }

}
```

#### Send a request to a client that can receive sub requests


```javascript
client {

  description "A new widget was received"
  uri "client:///example/v1/new/widget"

  request {
    description "Kiss the widget that was just received"
    uri "resource:///example/kiss/widget"
  }

  response {
    description "Confirm the widget was kissed"
    uri "resource:///example/kissed/widget"
  }

  response {
    description "Confirm the widget was received"
    uri "resource:///example/received/widget"
  }

  response {
    description "Reply with an error"
    uri "resource:///example/reply/error"
  }

}
```