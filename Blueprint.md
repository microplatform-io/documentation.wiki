###What exactly is the blueprint?

The blueprint is the contract between the client and the microservices. Your platform is defined by a blueprint, along with a set of protobufs. The blueprint uses a custom [IDL](https://en.wikipedia.org/wiki/Interface_description_language) that makes it easy for humans and computers to read and process.

http://www.programmableweb.com/news/how-to-design-great-apis-api-first-design-and-raml/how-to/2015/07/10

###How is the blueprint used?

+ The [client compiler](https://github.com/microplatform-io/documentation/wiki/Blueprint) reads the blueprint and generates the client library.
+ The [microservice compiler](https://github.com/microplatform-io/documentation/wiki/Blueprint) reads the blueprint and generates the microservice library.
+ Developers can quickly see how a microservice operates. This is extremely beneficial for developers that have to make changes to a microservice that someone else developed.
