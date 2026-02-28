## [Home](Home)
## [System Design](System-Design)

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

###### _Knowledge sharing_  
	Application Programming Interface (API) it's a way to provide the iteration between multiples applications. In API the principal word is Interface that can be described as the contract that the application provide to the other application to communicate.
API vs Web service: 
"Web services is a system developed to support the communication between two application machine2machine over the network"
- Web services are to M2M
- All WS is a API but not all API is a WS
- WS are over the HTTP protocol for communication

HTTP methods:
```
+---------+------+------------+
| Method  | Safe | Idempotent |
+---------+------+------------+
| CONNECT | no   | no         |
| DELETE  | no   | yes        |
| GET     | yes  | yes        |
| HEAD    | yes  | yes        |
| OPTIONS | yes  | yes        |
| POST    | no   | no         |
| PUT     | no   | yes        |
| TRACE   | yes  | yes        |
+---------+------+------------+
```
[4.2.1. Safe Methods](https://www.rfc-editor.org/rfc/rfc7231#section-4.2.1)
Request methods are considered "safe" if their defined semantics are essentially read-only;
[4.2.2. Idempotent Methods](https://www.rfc-editor.org/rfc/rfc7231#section-4.2.2)
A request method is considered "idempotent" if the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request.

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

**Life Cycle API Management**
– Planejar / Definir
– Desenvolver / Testar
– Publicar
– Suportar / Manter
– Retirar

**API Gateway**  
API Gateway é um Design Pattern que oferece um único ponto de entrada para APIs numa arquitetura de microsserviços, atuando como um proxy reverso que trata solicitações de clientes e encaminha ao serviço apropriado.

Funcionalidades de um API Gateway:  
– Cache de Respostas  
– Balanceamento de carga  
– Roteamento de requisições  
– Gerenciamento da autenticação e autorização  
– Monitoramento e análise de dados  
– Documentação de APIs

**Estratégia API First**  
A estratégia API First está no projeto e criação da API antes do
desenvolvimento do sistema, estabelecendo um contrato prévio entre equipes de backend e frontend.
Vantagens  
– Separação de preocupações (frontend vs backend)  
– Redução de interdependências  
– Expansão facilitada para diferentes dispositivos  
– Rapidez no desenvolvimento e entrega – Times trabalhando em paralelo

**Versionamento de APIs**
- Via URL
	- Domínio do site à https://api-v1.servidor.com/recurso
	- Caminho do recurso à https://api.servidor.com/v1/recurso
	- Parâmetro na query string à https://api.servidor.com/recurso?v=1  
- Via cabeçalho HTTP
	- Cabeçalho Accept à Accept: application/json;versao=1
	- Cabeçalho Customizado à Accept-Version: v1

[Versionamento Semântico](https://semver.org)
versão: "4 . 16 . 3"  
Patch
	- Correção de bugs  
Versão Maior
	- Possível quebra de compatibilidade  
Versão Menor
	- Compatibilidade retroativa
	- Funcionalidade depreciada, mas funcional
	- Refatoração interna  


_ref-9781492090632_
_ref-9781449317904_


#### #soap

Simple Object Access Protocol (SOAP)  
O SOAP é uma proposta robusta para a construção de APIs, que mescla complexidade e potência. Utiliza XML para definir comunicações estruturadas e se baseia em um par de cliente e servidor SOAP.

Advantages
• Comunicação estruturada e rica em recursos  
• Integração com sistemas corporativos  
Disadvantage
• Complexidade de implementação  
• Overhead devido ao uso de XML  
• Requer cliente e servidor SOAP

Estrutura: Protocolo baseado em XML Protocolo
Comunicação de Dados: Utiliza um padrão de mensagens baseado em XML  
Comunicação: Invoca serviços por meio de HTTP e RPC (remote procedure call)
Formato da Mensagem: Resultado codificado no padrão SOAP  
Compatibilidade com Javascript: Complexa 
Desempenho: Médio

Padrões de Documentação de APIs: [WSDL](https://www.w3.org/TR/wsdl20/)
Arquitetura  
• SOAP – Protocolo de troca de dados baseado em XML  
• XML – Linguagem de marcação para descrição dos dados  
• WSDL – Descritor de serviços baseado em XML  
• UDDI – Registro e descoberta de serviços

Estrutura da Mensagem SOAP  
• Envelope  
– Define o início e o final da mensagem  
– É obrigatório  
• Header (Cabeçalho)  
– Traz atributos opcionais da mensagem utilizada para o seu processamento  
– É opcional  
• Body (Corpo)  
– Possui o conteúdo da mensagem em formato XML  
– É obrigatório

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
  Princípios importantes de design de uma API RESTful
  - Definições do protocolo HTTP:
	  - Utilizar os métodos HTTP de maneira clara em função do seu propósito semântico:
		  - GET Recuperar um recurso (SELECT)
		  - POST Criar um recurso no servidor (INSERT)
		  - PUT | PATCH Alterar um estado de um recurso ou atualizá-lo (UPDATE)
		  - DELETE Remover um recurso (DELETE)
		  - OPTIONS Lista as operações de um recurso
  - Estrutura uniforme de Endpoint
	  - Uma URI intuitiva direta, auto-documentada, e compreensível
	  - Ter uma estrutura hierárquica semelhares a diretórios
		  - Ocultar a extensão da tecnologia empregada (.asp, .jsp, .php, etc)
		  - Manter tudo em caixa baixa (minúsculo)
		  - Evitar espaços nos caminhos da URI
		  - Evite parâmetros de QueryString, o máximo possível
  - Abordagem stateless (sem estado)
	  - Servidor não mantem estado sobre sessão do usuário/aplicação
	  - Toda requisição deve conter todas as informações requeridas (como parte da URI, na query string, no corpo ou no cabeçalho)
		  - Simplifica o servidor
		  - Maior escalabilidade uma vez que o servidor não mantém informações sobre sessão
		  - Servidores de balanceamento de carga não precisam se preocupar com dados de sessão
		  - Maior confiabilidade (recuperação de falhas)
  - Abordagem HATEOAS
	  - Hipertexto como mecanismo de estado da aplicação
  - Controle do versionamento da API
	  - Incorporar a versão do serviço na URI
  - Controle adequado do cache
		  - Valores para o cabeçalho Cache-Control
  - Documentação clara e adequada da API (OpenAPI Specification)
	  - Padrão para definição de APIs RESTful
	  - Independente de linguagem de programação
	  - Permite a geração automática de código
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

GraphQL é uma linguagem de consultas para dados em grafos e um ambiente que executa operações nos dados voltada para a criação de APIs.  
Vantagens  
– Endpoint único ao invés de diversas entradas como no padrão REST  
– Independente de linguagem, protocolo ou framework  
– Maior controle do cliente via linguagem de consulta (Graph Query Language)  
– Acabar com o Overfetching e o Underfetching  
– Redução do trafego de dados e o número de requisições  
– Reduz a necessidade de manutenções de uma API

Schema  
– Especificação de uma API GraphQL, escrita em uma linguagem denominada  
Schema Definition Language (SDL).  
– Estabelece os tipos de dados  
possíveis de serem em uma  
API baseada em GraphQL.  
– Define as operações de consulta  
(Queries) e alteração (Mutations)  
disponíveis no serviço que oferece  
a API GraphQL.

Tipo Objeto  
– Type define um objeto, o elemento mais básico do Schema GraphQL  
Tipos escalares  
– String – Para propriedades baseadas em texto (UTF-8).  
– Integer – Para propriedades numéricas.  
– Float – Para propriedades numéricas com uma parte decimal.  
– Boolean – Para propriedades binárias de um objeto (true ou false).  
– Unique identifiers (ID) – Para descrever um identificar único para um objeto. São serializadas com  
strings, porém possuem tratamento diferenciado.
Tipos enumerados  
– Tipo especial restrito a um conjunto particular de valores  
Listas  
– Definidas por meio do modificador de colchetes [ e ].
Tipo Query  
– Operações disponíveis em uma API GraphQL que permitem obter dados do servidor
Mutation  
– Operações disponíveis em uma API GraphQL que permitem modificar os dados  
no servidor e recuperar os dados modificados.
Resolvers  
– Funções que implementam a lógica por traz das queries e mutations definidas no  
Schema de um serviço.  
– Cada campo no Schema, deve ter um resolver correspondente que implementa  
o que é necessário para buscar os dados ou executar ações relacionadas.

GraphQL vs REST


________
#### #grpc

Google Remote Procedure Call (gRPC)  
gRPC utiliza o protocolo HTTP/2 com transmissão de dados binários.  
Prioriza desempenho e velocidade, especialmente para arquiteturas de microsserviços

Vantagens
Performance pela comunicação binária e multiplexação  
Geração automática de código

Desvantagens
Requer suporte a HTTP/2
Pode ser mais difícil de depurar devido à natureza binária
Maior curva de aprendizado em comparação com APIs REST

##### gRPC API
https://piotrminkowski.com/2023/09/15/introduction-to-grpc-with-quarkus/
________
#### #websocket

Websockets  
Protocolo aberto que permite comunicação em duas  
vias entre clientes e servidores  
Características  
• Conexão persistente entre cliente e servidor  
• Permite envio de mensagens a partir do servidor de maneira independente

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

Webhooks, as vezes chamados de callbacks HTTP são um um tipo de API,  
baseado em eventos, que permite o envio de notificações entre aplicações.  
Características  
– Disparados a partir de eventos específicos:  
ex: alteração em um pagamento, issues em um repositório GitHub  
– Acessíveis via URL disponível publicamente (endpoints)  
– Normalmente implementado via HTTP Post com payload JSON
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
