+ [Basic microservice that sends a response](https://github.com/microplatform-io/documentation/wiki/Blueprint-Cheat-Sheet#basic-microservice-that-sends-a-response)
+ Microservice that can send more then one type of response

### Basic microservice that sends a response

The client sends a `widget` object located in the `example` proto file, and receives back a `widget` object that is located in the `widgets` proto file.

```javascript
microservice {
  description "Get a widget"
  uri "microservice:///example/v1/get/widget"
  response {
    description "Successfully received a widget back"
    uri "resource:///widgets/reply/widget"
  }
}
```

### Microservice that can send more then one type of response

The client sends a `widget` object located in the `example` proto file, and receives back a `widget` object that is located in the `widgets` proto file.

```javascript
microservice {
  description "Get a widget"
  uri "microservice:///example/v1/get/widget"
  response {
    description "Successfully received a widget back"
    uri "resource:///widgets/reply/widget"
  }
}
```
