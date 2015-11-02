###What exactly is the blueprint?

The blueprint is the contract between the client and the microservices. Your platform is defined by a blueprint, along with a set of protobufs. The blueprint uses a custom [IDL](https://en.wikipedia.org/wiki/Interface_description_language) that makes it easy for humans and computers to read and process.

###How is the blueprint used?

+ The [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler) and the [microservice compiler](https://github.com/microplatform-io/documentation/wiki/Microservice-Compiler) are able to read a blueprint and generate libraries.
+ The blueprint can be parsed and documentation can be automatically generated.
+ A developer tasked with making changes to a microservice that someone else developed, can quickly see how the microservice interacts with the client by looking at the blueprint.


###History of the blueprint

The blueprint was originally developed as a way to write down all the microservices in a simple format that was both easy to read by a human, and easy to parse by a computer. The [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler) could input a blueprint along with a set of protobufs and output a client library.

Shortly after we had a working [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler), we realized  that the [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler) could take the blueprint and generate documentation that it would return with the compiled client library. As an added bonus, we also realized the [client compiler](https://github.com/microplatform-io/documentation/wiki/Client-Compiler) could generate sample code for each microservice and add it to the documentation. This was huge because it saved us from having to manually maintain documentation. We could now automatically generate documentation in markdown format and commit it to github.

![https://github.com/microplatform-io/documentation/blob/master/images/blueprint-to-documentation.png](https://github.com/microplatform-io/documentation/blob/master/images/blueprint-to-documentation.png)

It's envisioned that the blueprint can be a tremendous aid in the [API-first approach](http://www.programmableweb.com/news/how-to-design-great-apis-api-first-design-and-raml/how-to/2015/07/10) to defining services.


