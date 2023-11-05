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
##### _Knowledge sharing_  
	[Definition] 
#### #soap
________
#### #rest

##### REST API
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
  - HTTP:  _HTTP methods, status, headers, media types
	  - Always make proper use of the HTTP methods as specified
	  - **HEAD** should be used to retrieve response headers
	  - **OPTIONS** should be used to retrieve metadata that describes a resource’s available interactions
	  - **PUT** must be used to both insert and update a stored resource
	  - **PATCH** must be used to update part of the stored resource
	  - **POST** must be used to create a new resource in a collection
	  - **POST** must be used to execute controllers
	  - **DELETE** must be used to remove a resource from its parent
	  - _ [WIP - ch03](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch03.html)[WIP - ch04](https://learning.oreilly.com/library/view/rest-api-design/9781449317904/ch04.html)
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

Caching is an excellent solution but some guidelines it's nice to have in mind. **Consider the cost**: caching means storage the information in some place, the data needs some memory to be loaded and this memory should not be usable by process, environment, functions, etc; 

**Cache Allocation**: choose the perfect approach to place the cache (client-side, server-side or hybrid); **Security and Accuracy**:
###### Client-side cache
 Everything that is usually needed by the user and the information appropriate for cache can be kept locally. With this, the server will receive less requests and waiting time for response is shorter.
###### Server-side cache
 For the API the number of request/responses it's not affected, some time in this call/back is avoid but the goal is reduce the cost of the server, caching on server-side can target repeated process.  

###### CDN (Content Delivery Network) Caching 

###### REST API with HTTP Caching
 ***wip***: 
	 https://kennethlange.com/boost-your-rest-api-with-http-caching/
	 https://stellate.co/blog/deep-dive-into-caching-rest-apis
##### PoC Implementation
[WIP] [Code-repo](https://github.com/leonardopache/)

________
#### #graphql
________
#### #grpc

##### gRPC API
https://piotrminkowski.com/2023/09/15/introduction-to-grpc-with-quarkus/
________
#### #websocket
##### Websocket API
WIP https://hantsy.github.io/spring-reactive-sample/web/websocket.html
WIP https://developer.okta.com/blog/2018/09/25/spring-webflux-websockets-react
WIP https://kapil-raina.medium.com/reactive-websocket-with-spring-security-spring-cloud-streams-spring-cloud-functions-4fdce5b994e5
WIP https://www.baeldung.com/spring-5-reactive-websockets
WIP https://www.toptal.com/java/stomp-spring-boot-websocket

	Websocket it's a protocol that provide *Full duplex and async* communication between client/server over TCP/IP.

```mermaid
%% Websocket sequence diagram
sequenceDiagram
	alt	call upgrade policy
    client->>server: Client call ws://mywebsocket.com/chat
    server->>client: HTTP 101 response
    end
    alt bidierctional messages
    server->>client: send data 1
    server->>client: send data 2
    client->>server: send msg
    end
    alt	server close channel
    server->>client: close
    client->>server: close response
    end
```

	Events:
		- Open
		- Message
		- Error
		- Ping/Pong
		- Close
	Methods:
		- Send
		- Close
	Attributes:
		- readyState
		- bufferedAmount
		- protocol

	Communication:
	- Client start communication sending HTTP request (Upgrade)
	- Server HTTP 101 Response
	- Bidirectional Websocket message allowed for undeterminated time or until the server close Connection
	
	Benefits:
	- Reduce workload on server operations, good for real-time stream. 
	- Faster communication in both sides
	- Can transfer big amount of data in multiples messages.
##### PoC Implementation
[WIP] [Code-repo](https://github.com/leonardopache/)
________
#### #webhook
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

