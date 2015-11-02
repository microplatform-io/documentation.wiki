###What exactly is the blueprint?

The blueprint is the contract between the client and the microservices. Your platform is defined by a blueprint, along with a set of protobufs. The blueprint uses a custom [IDL](https://en.wikipedia.org/wiki/Interface_description_language) that makes it easy for humans and computers to read and process.

###How is the blueprint used?

+ The [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler) and the [microservice compiler](https://github.com/microplatform-io/documentation/wiki/Microservice-Compiler) are able to read a blueprint and generate libraries.
+ A developer tasked with making changes to a microservice that someone else developed, can quickly see how the microservice interacts with the client by looking at the blueprint.


###History of the blueprint

The blueprint was originally developed as way for the [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler) to know what all the microservices were, so that it could generate a client library.


http://www.programmableweb.com/news/how-to-design-great-apis-api-first-design-and-raml/how-to/2015/07/10

