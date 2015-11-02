+ [Microservice that sends a single response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-sends-a-single-response)
+ [Microservice that can send more then one response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-can-send-more-then-one-response)
+ [Microservice that can receive sub requests](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#microservice-that-can-receive-sub-requests)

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

### Microservice that can send more then one response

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
    description "Failed to get a widget"
    uri "resource:///example/reply/error"
  }
}
```

### Microservice that can receive sub requests

The client sends a `Widget` object located in the `example` proto file, and can receive either a `Widgets.WidgetInstance` or an `Example.Error` object back. The client can also send a sub request containing an `Example.Widget` object.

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
    uri "resource:///widgets/reply/widget-instance"
  }

  response {
    description "Failed to get a widget"
    uri "resource:///example/reply/error"
  }
}
```
