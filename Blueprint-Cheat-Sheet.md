+ Basic microservice that sends a response

## Basic microservice that sends a response

The client sends a `widget` object located in the `example` proto file, and receives back a `widget` object that is located in the `example` proto file.
```javascript
microservice {
  uri "microservice:///example/v1/get/widget"
  response {
    description ""
    uri "resource:///example/reply/widget"
  }
}
```
