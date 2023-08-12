> [!NOTE] short description and summary 
> - [WIP] [API Design Patterns](#api-patterns)
> 	- [SOAP](#soap)
> 	- [REST](#rest)
> 	- [GraphQL](#graphql)
> 	- [gRPC](#grpc)
> 	- [Websocket](#websocket)
> 	- [Webhook](#webhook)
> - [WIP] [OpenAPI / Swagger](#openapi)
> - [Useful information](#commands)

### <ins>API Design Patterns</ins>  
________
##### #api-patterns
#### _Knowledge sharing_  
	[Definition] 
#### #rest
 _REST API_ 
 REST stands for Representational State Transfer. 
 
 - Architectural Constraints:
	 - Uniform interface: API must define contracts for resources which are exposed,
	 - Client–server: Means that client and server applications must be able to evolve without any dependency on each other. Keep it simple, client should knows only resources URI's.
	 - Stateless: Make all calls client-server interactions stateless.
	 - Cacheable: Caching shall be applied to resources when applicable, and then these resources MUST declare themselves cacheable
	 - Layered system: Means REST allows you to work with multi-layer services architecture.
	 - Code on demand (optional): Apart of results in form of xml or json it's optional and acceptable return executable code, API to get rendering code for the UI. 
	_ref-9781449317904-ch01_ 
 
  REST API Design
  - HTTP:  _HTTP methods, status, headers, media types  _ [WIP - ch03](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch03.html)[WIP - ch04](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch04.html)
  - URI's _URI format, design, path, query, Resource design, model, archetypes, HTTP methods, status,  _[WIP - ch02](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch02.html)
  - Representations  _Body, Hypermedia, Media Type _[WIP - ch05](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch05.html)
  - Management  _Version, Security, Response Representation Composition, Hypermedia _[WIP - ch06](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch06.html)
  _ref-9781449317904_
##### Caching
 For REST API be cacheable is one of the architectural constraints. The caching can be applied at Client-side. 
 Headers to control caching behavior:
 - Expires:
 - Cache-control:
 - ETag:
 - Last-Modified:

 Improvements of caching:
 - Reduce bandwidth
 - Reduce latency
 - Reduce load on servers
 - Hide network failures/unavailable 

Caching is an excellent solution but some guidelines it's nice to have in mind. **Consider the cost**: caching means storage the information in some place, the data needs some memory to be loaded and this memory should not be usable by process, environment, functions, etc; **Cache Allocation**: choose the perfect approach to place the cache (client-side, server-side or hybrid); **Security and Accuracy**:
###### Client-side cache
 Everything that is usually needed by the user and the information appropriate for cache can be kept locally. With this, the server will receive less requests and waiting time for response is shorter.
###### Server-side cache
 For the API the number of request/responses it's not affected, some time in this call/back is avoid but the goal is reduce the cost of the server, caching on server-side can target repeated process.  

###### CDN (Content Delivery Network) Caching 

###### REST API with HTTP Caching
 ***wip***: 
	 https://kennethlange.com/boost-your-rest-api-with-http-caching/
	 https://stellate.co/blog/deep-dive-into-caching-rest-apis

#### PoC Implementation
##### [WIP] [Code-repo](https://github.com/leonardopache/)

Examples to install / run / call:
- Install 
	`npm install`

_____
### <ins>OpenAPI / Swagger</ins>  
________
##### #openapi

#### Libraries used
```sh
dependencies needed
```

#### _Knowledge sharing_  
	[Definition] 

#### PoC Implementation
##### [WIP] [Code-repo](https://github.com/leonardopache/)

Examples to install / run / call:
- Install 
	`npm install`

_____
### <ins>Useful commands</ins>
____
##### #commands 

