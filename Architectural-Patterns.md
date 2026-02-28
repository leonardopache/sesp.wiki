## [Home](Home)
## [System Design](System-Design)

> [!NOTE] short description and summary 
> - [Quality attributes](#quality-attributes)
> - [Client/Server Multi-tier](#multi-tier)
> - [Micro-kernel](#micro-kernel)
> - [WIP] [SOA](#soa)
> - [Microservices](#microservices)
> - [WIP] [Integration patterns](#integration-patterns)
> - [Event-Driven](#event-driven)
> - [Serverless](#serverless)
> - [WIP] [Big Data](#big-data)
> - [WIP] [Cloud software-defined](#cloud)
> - [WIP] [Hexagonal](#hexagonal)
> - [WIP] [OO Patterns](#oo-patterns)
> - [WIP] [Cloud Native architecture design](#cloud-native-arch-design)

### <ins>Quality attributes / Architectural characteristics</ins>  
________
##### #quality-attributes

#### _Knowledge sharing_  
> A Software architecture is the set of design decisions which, if made incorrectly, may cause your project to be cancelled.” (ROZANSKI; WOODS, 2011)

==Architecture is a set of Structures==: 
 - **Component-and-connectors structures (C&C):** describe how the runtime elements have behaviour (component) and interaction (connectors). Components can be services, clients, servers, etc and connectors are the way of communication such as call return, pipes, process synchronisation, etc.
 
  C&C helps to answer questions like:
   - What are the major executing components and how do they interact at runtime?
   - What are the major shared data stores?
   - Which parts of the system are replicated?
   - How does data progress through the system?
   - Which parts of the system can run in parallel?
   - Can the system’s structure change as it executes and, if so, how?
  
  Useful C&C structures:
   - Service structure: units are services that interoperate through coordination mechanism, such as messages. Help engineer a system composed of components that may have been developed independently of each other.
   - Concurrency structure: allows the architect to determine opportunities for parallelism and the locations where resource contention may occur

 - **Module structures:** partition systems into implementation units, showing how a system is structured as set of code. Modules represent specific computational responsibility and it's the base of program team assignment. Modules are like classes, packages, layers, etc. Relations between modules follow the UML notation (uses, generalisation (is a), and  is part of).
 
  Modules helps to answer questions like:
   - What is the primary functional responsibility assigned to each module?
   - What other software elements is a module allowed to use?
   - What other software does it actually use and depend on?
   - What modules are related to other modules by generalisation or specialisation (i.e., inheritance) relationships? 

  Useful Module structures
   - Decomposition structure: modules that are related to each other by the “is-a-submodule-of” relation.
   - Uses structure: units are related by the uses relation. One unit of software uses another if the correctness of the first requires the presence of a correctly functioning version of the second.
   - Layer structure: modules are layers and it's an abstraction that provide a set of services.
   - Class (or generalisation) structure: modules are classes, and they are related through an “inherits-from” or “is-an-instance-of” relation.
   - Data model: describes the static information structure in terms of data entities and their relations.

 - **Allocation structure:** mapping from software structures to the system's non-software structure such as organisation, development, test and execution environments. 
 
  Allocation helps to answer questions like:
   - Which processor(s) does each software element execute on?
   - In which directories or files is each element stored during development, testing, and system building?
   - What is the assignment of each software element to development teams?

  Useful allocation structures
   - Deployment structure: shows how software is assigned to hardware processing and communication elements.
   - Implementation structure: shows how software elements are mapped to the file structures in the system’s development, integration, test, or configuration control environments.
   - Work assignment structure: assigns responsibility for implementing and integrating the modules to the teams that will carry out these tasks

==Quality attributes==:
 The architectural attributes, or the *"ilities"* attributes that will drive the architecture decisions. 
   It's a group of keys that will define and help the construction/evolution of the software.

 Most commons attributes: [Complete List](https://en.wikipedia.org/wiki/List_of_system_quality_attributes)
 - Usability (UX)
 - Performance (Speed, Efficiency, Resource Consumption, Capacity, Scalability)
 - Security ()
 - Reliability (Availability, Robustness/Durability/Resilience, Recoverability/Survivability, Predictability, Accuracy)
 - Extensibility ()
 - Interoperability ()
 - Supportability (Serviceability, Maintainability, Sustainability, Repair Speed, Testability, Flexibility, Installability)

==FURPS+== 
 developed by HP, it's an acronym for some quality attributes (functional and non-functional requirements)
 ***F**unctionality*, ***U**sability*, ***R**eliability*, ***P**erformance*, ***S**upportability*
 **+** was add later to represent restrictions like Design, Implementation, Interfaces or Physical constraints.
________
### <ins>Client/Server Multi-tier</ins>  
________
##### #multi-tier

#### Multi-Tier Software Design
 Have the potential to be spread the computer resources separated on multiple computers. Each logical function is usually referred as a layer or tier, receives inputs and provide outputs to other layers. 
```mermaid
---
title: Layers
---
flowchart LR
	A[Request]
	B[Presentation]
	C[Logic]
	D[Accessor]
	E[Persistence]
	A --- B
	B --- C
	C --- D
	D --- E
```
- Persistence: Storage layer.
- Accessor: Are responsible for execute queries in persistence layer.
- Logic: Layer that receive user inputs process, persists and return some output.
- Presentation: How to show the app information well structured and friendly for the user.
- Requester/ Consumer: Every actor that execute actions in the application
- Elsewhere: Every external communication/integration needed by the application. 

Principal pro/cons of Multi-Tier:
	+ Modularity
	+ Reliability
	+ Division of responsibility
	+ Performance and scalability
	- Network latency
	- Security (More communication point to cover)
#### MVC Model View Controller
```mermaid
---
title: MVC
---
flowchart LR
	A(View)
	B(Controller)
	C(Model)
	A --> B
	B --> A
	B --> C
	C --> B
```
The controller is placed between the view and model in such a way that they can communicate to each other only through the controller.
- View layer represent the final output and also is used to accept Inputs
- Controller is the intermediary and will parse the inputs from user and output from model
- Model manage the data and business logic of the application 

Ref: isbn 9781484290699-[ch2](https://learning.oreilly.com/library/view/ios-architecture-patterns/9781484290699/html/531999_1_En_2_Chapter.xhtml)
#### MVP Model View Presenter
```mermaid
---
title: MVP
---
flowchart LR
A(View)
B(Presenter)
C(Model)
A -->|User action| B
B -->|Update UI| A
B -->|Update model| C
C -->|Model changed| B
```
This model from 1990's is a derivation of MVC, is used to build *user interfaces* and different of his predecessor, the Presenter layer act like a *middle-man* and all presentation logic is pushed to this layer. The benefits achieved with this pattern are facilitate of automated UnitTest, separation of concerns in the presentation, usually the relation of view and presenter is 1:1 but is possible have multiples presenters for complex view.
- View: interface that display data (from model) and route user commands to the presenter act the data. 
- Presenter: the middle-man between view and model, receive data from model and formats it for the view.
- Model: interface defining the data to be displayed.

Ref: isbn 9781484290699-[ch3](https://learning.oreilly.com/library/view/ios-architecture-patterns/9781484290699/html/531999_1_En_3_Chapter.xhtml)
#### MVVM Model View ViewModel
```mermaid
---
title: MVVM
---
flowchart LR
A(View)
B(ViewModel)
C(Model)
A <-->|Data binding| B
B -->|Notifies| C
C -->|Updates| B
```
This model is from 2000's and it try to simplify event-driven programming of web interfaces. It's the evolution of MVP and the presenter layer is replaced by ViewModel and the main difference, the 1:1 reference between view and presenter doesn't exists, the ViewModel has no reference to the View.
- View: combination of *ViewUI* (show data to user) and *ViewUIController* (coordinator routing, navigation). The view doesn't have any logic and the view can have multiples ViewModel.
- ViewModel: Link between View and Model, ViewModel is owned by the View and Model is owned by the ViewModel.
- Model: as in MVC or MVP model are components in charge of business logic, and storing/manipulating the application data.

Ref: isbn 9781484290699-[ch4](https://learning.oreilly.com/library/view/ios-architecture-patterns/9781484290699/html/531999_1_En_4_Chapter.xhtml)
#### VIPER View Interactor Presenter Entity Router
```mermaid
---
title: VIPER
---
flowchart LR
 A(View)
 B(Presenter)
 C(Router)
 D(Interactor)
 A -->|View owns Presenter| B
 B -->|Presenter owns Router| C
 B -->|Presenter owns Interactor| D
 subgraph sub
  direction TB
  Sercice-->Entity
  end
 D --> Sercice
```
This model is from 2014 and was the first attempt to apply the Clean Architecture where each component has a unique responsibility. 
View: UIViewController
Interactor: Component that contains the business logic
Presenter: Central component, receive interaction from View, receive information from Interactor as simple data (not entities) and it handles navigation to other screens using the Router.
Entity: Object models
Router: Responsibilities regarding the creation and navigation between screens

Ref: isbn 9781484290699-[ch5](https://learning.oreilly.com/library/view/ios-architecture-patterns/9781484290699/html/531999_1_En_5_Chapter.xhtml)

Ref:
- ISBN 9780127323503 
- ISBN 9781484279717 
- ISBN 9781484290699
________
### <ins>Microkernel</ins>  
________
##### #micro-kernel

https://learning.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch03.html#idm46407727675072

#### _Knowledge sharing_  
 Also referred as plugin-architecture pattern allows you to add additional features as a plugins to the core application, the key point is extensibility and feature separation. 

```mermaid
---
title: Microkernel
---
flowchart LR
 subgraph Core
    System
 end
B(Plugin Component)---Core
C(Plugin Component)---Core
Core --- D(Plugin Component)
Core --- E(Plugin Component)
```
##### Core system:
Traditionally the core system contains a minimal functionality required to make it functional. The core needs to know about what plugins modules are available and how to get them. A common way is through some plugin registry. The registry contains information about each plugin, including things like its name, data contract, and remote access protocol details.
##### Plugin modules:
Are stand-alone and independent  that contain specialised, additional or custom logic that is meant to enhance/extend to the core to produce additional business capabilities. it is important to avoid dependency issues between plugins keeping they independent/isolated or keep a minimum communication. 
##### Plugin/Core connection:
	- OSGi (Open Service Gateway initiative)
	- Messaging
	- Web services
##### ***Pros/Cons of the pattern***
 **\+ Overall agility:** Good agility in changes as it's prepared to adopt custom implementations and make it isolated.
 **\+ Deployment:** Good point based on how the pattern is implemented, but the modules can be add dynamically to the core in runtime execution.
 **\+ Testability:** Good also because the isolation of the modules, it can be easy testable mocking the core.
 **\+ Performance:** Good, with this pattern the build of the application can be customised to include only is needed.
 **\- Scalability:** Low because the concept of a core application it can be a challenge to scale. 
 **\- Complexity in development:** Low, this architecture is based on design and contract governance what is complex to implement. Contract versioning, plugin registry, plugin granularity, etc.

Ref:
- ISBN-9781491971437
________
### <ins>SOA</ins>  
________
##### #soa
https://learning.oreilly.com/library/view/architectural-patterns/9781787287495/45460494-ac40-47e3-9d76-731dd2a48e12.xhtml

#### _Knowledge sharing_  
SOA is an architectural style of services. It defines standards and ways to desing and develop a service. Service is the logical representation of repeatable business activities. At the end, SOA is essentially a collection of serices, and those services communicate with each other. Services are operations or functions well-defined, self-contained and independent of other service. 
##### What is SOA
 
- Life cycle
	- Services are **discoverable** based a set of communication standards (WSDL/SOAP/REST)
	- Design the service and **deliver** it in a proper way as model-driven business function-specific
	- It's important the customers meet the ROI so the development and deployment could happen in an iterative and agile way
	- Governance and feedback is important to achieve the ROI as soon as possible
- Characteristics:
	- Service interconnectivity
	- Service standard interfaces and level agreements
	- Event-driven and messaging 
	- Flexible
	- Evolution
- Principles of SOA
	- Service contract well defined
	- Service interoperability (share information between the services)
	- Service abstraction
	- Service autonomy
	- Service composability
	- Service discoverability
	- Service loose coupling
	- Service reusability
	- Service statelessness
##### SOA design patterns
- Service messaging => Service communication asynchronous, loose coupling implementation, best fit for concurrency
- Message screening => Eliminate types of infection attacks, protect services from malicious content, service validate messages independent of client validation
- Agnostic services
- Atomic service transaction => rollback mechanism across message-based services, stateless principle
- Authentication broker
- Message origin authentication
- Service façade
- Multiple service contracts
- Service callback
- Event-driven messaging
- Service refactor
- Metadata centralization

##### SOA vs Microservices

Ref:
- ISBN-9781787287495
_____
### <ins>Microservices</ins>  
________
##### #microservices

Review this chapter and upgrade it https://learning.oreilly.com/library/view/architectural-patterns/9781787287495/45854889-267b-45bb-b951-a54c22f5d850.xhtml

#### _Knowledge sharing_  
 Microservices came to try to solve problems in keep the maintenance and upgrade of monolithic application when it size and complexity became a nightmare. To do this the idea is do the usage of multiple design patterns to split the application as [DDD](Design-Patterns#ddd) in multiples small application (*micro*) where can operate totally isolated to the other , it include that each *ms* has your own DB, and the communication is based on lightweight protocols (*services*). 
 
**Benefits of microservices:**
- Improvement in continuous delivery with more simple *testability*.
- Small services and the independence between each other contribute to easily *maintainability*, *deployability* and *scalability*
- Better fault isolation
- As the communication use patterns common to multiples languages it's possible to use new technologies easy and combine different technologies.
- Contribute to the teams be more autonomous

**In opposite, there are some drawbacks in this architecture:**
- Challenge to define the set of services
- Complexity application require a careful coordination between the services 
- Deployment of isolation services can impact in multiples points in the application
- Working with distributed system is complex
#### Communication [WIP communitcation Patterns ](https://learning.oreilly.com/videos/event-driven-microservices/9781491944165/9781491944165-video239915/)
**_REST_**
 read the complete description [here](API-Integration#rest)
**_gRPC_**
 read the complete description [here](API-Integration#grpc) 

**_Event-Driven Microservices_**


#### Microservices Chassis [WIP]
https://learning.oreilly.com/videos/developing-microservices-using/10000MNHV202252/

Ref:
_____
### <ins>Integration patterns</ins>  
________
##### #integration-patterns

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

Ref: https://learning.oreilly.com/library/view/enterprise-integration-patterns/0321200683/

_____
### <ins>Event-Driven</ins>  
________
##### #event-driven
Review this chapter to maybe add something https://learning.oreilly.com/library/view/architectural-patterns/9781787287495/dd57ac86-dadf-486b-9ecd-068e1f8ffc59.xhtml
#### _Knowledge sharing_  
	Decoupled systems that run in response to events. 
The event-driven pattern is a distributed asynchronous architecture pattern used to produce highly scalable applications. It can be used for small or large/complex applications. It is made up of highly decoupled event processing components that asynchronously receive and process events.
##### **_Process streaming_:**
 Usually related to real-time processing, streaming refer to a programming architecture where data is computed as it is produced or received. 
##### **Event collaboration pattern:** 
 Is often used to build collaboration between services in a single business workflow where each service listening to events and then creating new ones.
- *Command, Events Documents and Queries:*
	- ***Commands*** -> is a request to a given service to perform an action and thus can be rejected or fail a validation. 
	  - Should be named with a verb in the imperative form. *(CreateOrderCommand)*.
	  - Typically, commands affect one service and a specific domain.
	  - They usually aren’t published to several subscribers, only one.
	  - Often commands are messages but a command can also be an HTTP request if the service receives changes through an API instead of a message broker.
	- ***Events*** -> The common block of event-driven architectures, notify that something has changed in a domain, are used to pass information throughout the architecture’s components.
	  - Should be named in the past participle verb and inform that something has happened. *(OrderCreatedEvent)*. 
	  - As they are facts, something that already happened, aren’t liable to be rejected.
	  - They are often published to several consumers and can accommodate new consumers in the future.
	- ***Documents*** -> Similar to events, are published when a given aggregate or entity changes, but they contain all the entity’s information (not only the information related to the change).
	  - They often are triggered by changes in the aggregate. 
	  - They often don’t give information about what change triggered the document.
	  - Each receiver would have to interpret it in the way that made sense to that service.
	- **Queries** -> Used to request information from a service’s data.
	  - Typically, they aren’t messages.
	  - They are often synchronous requests like an HTTP request.
	  - They never change state, simply request information.
- *Message Brokers:* In broker topology there is no central event mediator, the message flow is distributed across the event processor components. This topology is useful when you have a simple event processing flow and you don't need a central event orchestration. In this topology a ***broker*** component contains all of the event channel within the event flow, event channels can be messages queue or topics, or both. 
- *Mediators:* 
```mermaid
---
title: Mediator topology
---
flowchart LR
 B(Event)--> Q[/Event Queue/]
 Q -->  W(Event Mediator)
 W --> G[/Event Channel/]
 G --> U(Event Processor)
```
 Useful for some level of orchestration to process the events, the principal components are event queue, event mediator, event channels and event processors.
	- *Event:* Start point, when something is sent to an queue
	- *Event queue:* Used to transport the message to the mediator
	- *Event mediator:* Receive the event and orchestrates it by sending asynchronous to the event channel to process the event.
	- *Event channel:* Can be either message queues or message topics (most common), so that can be processed by multiple event processors.
	- *Event processor:* It's a component that contain the application business logic necessary for processing the event. It's self-contained, independent and decoupled.
- *Events for notification:* The system sends event messages to **notify** other systems of a change in its domain. The system that send the notification doesn't really care much about the response. 
##### **Stateful Patterns:**
- *Event sourcing:* The principal source of truth become the event store, whenever makes a change of state, this changes are recorded in a way that the system state can be rebuild reprocessing the events at any time in the future.
- *CQRS (Command Query Responsibility Segregation):*  is the notion of having separate data structures for reading and writing information. Strictly CQRS isn't really about events, in complex domains, a single model for reads and writes gets too complicated, and we can simplify by separating the models. Using CQRS has measured against the additional complexity of having separate models.
- *Event-Carried State Transfer:* Update clients of a system in a way that they don't need to request to the source for information to do the work. Basically the copy of the data will be replicated in multiples clients, it's a downside, but all clients gain in resilience, if the source is down the clients continue working because already has the information.
##### Consistency and Concurrency in Event-Driven System: ([wip ch-11](https://learning.oreilly.com/library/view/designing-event-driven-systems/9781492038252/ch11.html))
- Eventual Consistency:
- The single writer principle:
- Atomicity with transactions:
- Identity and concurrency control:
##### Common Event-Driven Patterns: ([wip ch-3.1.6](https://learning.oreilly.com/library/view/practical-event-driven-microservices/9781484274682/html/517201_1_En_3_Chapter.xhtml))
- Send/Receive Pattern:
- Publish/Subscribe Pattern:
- Request/Response Pattern:
- SAGA Pattern:
##### Request vs. Event driven services
 In a single sentence, Request-Driven services are typically synchronous API (REST) while Event-Driven services use event queues. 
Request-driven: is suitable in cases that events are not benefit, where the asynchronous characteristics of events doesn't fits, *PS. avoid the pitfall of using a high quantity of request-driven services throughout the whole architecture*. Using request-driven services in specific use cases maybe makes sense.
##### Pitfalls and Anti-patterns:
<u>Faking Synchronous Responses:</u>  when using event-driven approach we should embrace the asynchronous nature and the eventual consistency (or slight inconsistency) that it imply. Never block to a synchronous response.
<u>Command Publishing:</u> Keep the relation of one command  to one service, if feel that the command need to be published to different services, or the command has much responsibility or there is a problem in domain separation.
<u>Passive-Aggressive Events:</u> hide in an event the expectation to the recipient carry out an action. Good explanation by [Hugo Filipe in Practical Event-Driven Microservice Architecture.](https://learning.oreilly.com/library/view/practical-event-driven-microservices/9781484274682/html/517201_1_En_3_Chapter.xhtml#:-:text=Much%20like%20when,do%20the%20dishes.) *"Much like when my wife states that there are dirty dishes in the sink, she is stating the fact that there are dirty dishes in the kitchen, much like an event, but it has a hidden message behind it – that I really should do the dishes."*

**Why to use:**
- Integration of heterogeneous systems
- Provide decoupled services communication
- Scale and fail independently
- Agile development

Ref. 
- ISBN:9781484274682
- ISBN:9781492038252
  [Martin Fowler - event-driven](https://martinfowler.com/articles/201701-event-driven.html)
- ISBN:9781491971437
_____
### <ins>Serverless</ins>  
________
##### #serverless
#### _Knowledge sharing_  
	Amazon released its Lambda serverless platform in 2014 but only 5 years late it became a hot topic and many organisations are working to include it in their IT solutions.
 
>*"An architectural approach to software solutions that relies on small independent functions running on transient servers in an elastic runtime environment."* 

serverless paradigm has become popular as the network has become an ever-larger factor in designing and implementing applications. The server-side application worked fine even if the client applications could not connect to it all the time. The term  serverless is commonly associate with FaaS *(functions as a service)* and can be also associate to BaaS *(backend as a service)*. 
##### Why to use
 The serverless paradigm can provide an application working fine even if the client application could not connect to it all the time. 

Pros/Cons:
\+ Developers can spend less time coding against the network and focus in the features implementation reducing the costs too.
\+ Separating the platform from the code you easily deal with problems such scaling or reliability.
\+ More fine-grained adjustment in the hosting costs as companies don't need to have idle server capacity.
\- Spinning up machines takes time
\- Debugging is more complicated as the information sail from different machines that disappear at time.
\- Added work is needed to provide tracing and monitoring solutions
\- Security can be more demanding in a serverless environment.
\+ Serverless helps to getting "done" faster.
##### Features of Serverless platform
- **Event-Driven**: A key element in serverless systems is the ability to easily support event-driven architectures. If your architecture relies on of event-driven messages like *Event notification, Event-carried state or Event-sourcing*, a serverless solution may be a good choice.
- **Auto-Scaling:** For systems that need to handle lots of small data messages from lots of independent components, a streaming data platform makes sense. They are designed to handle thousands of small messages per second.
- **Stream Data:** is the ability to scale the size and capacity of your solution automatically.
- **Fault Tolerance:** Continue to successfully operate even in the face of failures.
##### Serverless Platform blueprint
- **AWS Lambdas:** [Reference](https://aws.amazon.com/lambda/)
	- ***Supported Languages:*** basically support Java, Go Nodejs, C#, Python and Ruby. More can be added with the [runtime API](https://docs.aws.amazon.com/lambda/latest/dg/runtimes-custom.html)
	- ***Security options:*** AWS IAM.
	- ***API routing:*** AWS API Gateway.
	- ***Workflow and Orchestrations:*** AWS Step Functions. 
	- ***Metrics and Monitoring:*** AWS CloudWatch
- **Microsoft Azure Functions:** [Reference](https://azure.microsoft.com/en-us/products/functions/)
	- ***Supported Languages:*** C#, JavaScript, TypeScript, Java, PowerShell and Python
	- ***Security options:*** SSL Certificates, Microsoft Active Directory or OAuth providers. 
	- ***API routing:*** Azure API Management
	- ***Workflow and Orchestrations:*** Azure Durable Functions, Azure Logic Apps or Microsoft’s Power Automate.
	- ***Metrics and Monitoring:*** Application Insights 
- **Google Cloud Functions:** [Reference](https://cloud.google.com/functions)
	- ***Supported Languages:*** Node.js, Python, and Go.
	- ***Security options:*** Google Cloud Platform (GCP) account.
	- ***API routing:*** API management functionality or Cloud Endpoints.
	- ***Workflow and Orchestrations:***  Cloud Composer based on Apache Airflow.
	- ***Metrics and Monitoring:*** Stackdriver Monitoring or audit logging.

- **Open source options:**
	One point to take in consideration is that in these projects you have to deal with the computer infrastructure that is already provided and very well integrated in a proprietary vendor.
	- [The Serverless Framework](https://www.serverless.com/framework/docs/) – Build applications on AWS Lambda and other next-gen cloud services. Also [Claudia](https://github.com/claudiajs/claudia) and [Zappa](https://github.com/zappa/Zappa) works in a similar way.
	- [AWS SAM - Serverless Application Model](https://aws.amazon.com/serverless/sam/)
	- [Apache OpenWhisk](https://openwhisk.apache.org/) - is an open source, distributed Serverless platform that executes functions (fx) in response to events at any scale. OpenWhisk manages the infrastructure, servers and scaling using Docker containers so you can focus on building amazing and efficient applications.
	- [Fission](https://fission.io/) - is a framework for serverless functions on Kubernetes. Write short-lived functions in any language, and map them to HTTP requests (or other event triggers).
	- [OpenFaaS®](https://github.com/openfaas/faas) - makes it easy for developers to deploy event-driven functions and microservices to Kubernetes without repetitive, boiler-plate coding. Package your code or an existing binary in an OCI-compatible image to get a highly scalable endpoint with auto-scaling and metrics.
	- [CNCF Serverless WG](https://github.com/cncf/wg-serverless)- Cloud Native Computing Federation Serverless Working Group, what a name :) but there are some nice info there, [whitepaper](https://github.com/cncf/wg-serverless/blob/master/whitepapers/serverless-overview/cncf_serverless_whitepaper_v1.0.pdf)

Ref:
- ISBN:9781492074915
- ISBN:9781492059882
- https://martinfowler.com/articles/serverless.html
_____
### <ins>Big Data</ins>  
________
##### #big-data
https://learning.oreilly.com/library/view/architectural-patterns/9781787287495/f7942d4d-0f3c-4aed-ac2c-42a61867d40b.xhtml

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
### <ins>Cloud software-defined</ins>  
________
##### #cloud

#### _Knowledge sharing_  
	Use one provider to build an architecture that better fits with the requirements (functional and not-funtional). The level of dependency with provider can go from use only an Insfrastructure in clound (IAAS), use the cloud plataform to build your own soluction (PASS) or just use a soluction already available from a provider (SAAS). 

The models bellow are ordered from most manageable by the customer to the provider.
 Private cloud:
 IaaS:
 CaaS:
 PaaS:
 FaaS:
 SaaS: 

Models of cloud deployments:
 Public cloud:
 Private cloud:
 Hybrid cloud:
 Community cloud:
 Multi cloud:

Arquitectural requirements: 
 Functional:
 Non-functional:


#### PoC Implementation
##### [WIP] [Code-repo](https://github.com/leonardopache/)

_____
### <ins>Hexagonal</ins>  
________
##### #hexagonal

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
### <ins>OO Patterns</ins>  
________
##### #oo-patterns

https://learning.oreilly.com/library/view/architectural-patterns/9781787287495/3e743795-bd1a-4ae3-bee9-5041ea2aeff6.xhtml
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


### <ins>Cloud Native architecture design</ins>  
________
##### #cloud-native-arch-design

https://learning.oreilly.com/library/view/architectural-patterns/9781787287495/ea7a81f1-7483-4865-8de3-b61675199994.xhtml
https://learn.microsoft.com/en-us/azure/architecture/patterns/
#### _Knowledge sharing_  
	[Definition] 

Microservices Architecture and Design:

Event-Driven Architecture:

Serveless Architecture:

Cloud Native Data Architectures:

#### PoC Implementation
##### [WIP] [Code-repo](https://github.com/leonardopache/)

_____
### <ins>placeholder</ins>

##### #placeholder 
