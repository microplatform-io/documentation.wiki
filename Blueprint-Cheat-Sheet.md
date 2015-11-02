+ [Microservice that sends a single response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#basic-microservice-that-sends-a-response)
+ [Microservice that can send more then one type of response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-can-send-more-then-one-type-of-response)

### Microservice that sends a single response

The client sends a `Widget` object located in the `example` proto file, and receives back a `WidgetInstance` object that is located in the `widgets` proto file.

```javascript
microservice {

  description "Get a widget"
  uri "microservice:///example/v1/get/widget"

  response {
    description "Successfully received a widget back"
    uri "resource:///widgets/reply/widget-instance"
  }
}
```

### Microservice that can send more then one type of response

The client sends a `Widget` object located in the `example` proto file, and can receive either a `Widgets.WidgetInstance` or an `Example.Error` object back.

```javascript
microservice {

  description "Get a widget"
  uri "microservice:///example/v1/get/widget"

  response {
    description "Successfully received a widget back"
    uri "resource:///widgets/reply/widget-instance"
  }

  response {
    description "Failed to retrieve a widget"
    uri "resource:///example/reply/error"
  }
}
```
