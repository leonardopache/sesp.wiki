> [!NOTE] short description and summary 
> - [Quality attributes](#quality-attributes)
> - [WIP] [Client/Server Multi-tier](#multi-tier)
> - [WIP] [Micro-kernel](#micro-kernel)
> - [WIP] [SOA](#soa)
> - [WIP] [Microservices](#microservices)
> - [WIP] [Integration patterns](#integration-patterns)
> - [WIP] [Event-Driven](#event-driven)
> - [WIP] [Serverless](#serverless)
> - [WIP] [Big Data](#big-data)
> - [WIP] [Cloud software-defined](#cloud)
> - [WIP] [Hexagonal](#hexagonal)
> - [WIP] [OO Patterns](#oo-patterns)
> - [WIP] [Cloud Native architecture design](#cloud-native-arch-design)
> - 
> - [Useful information](#commands)

### <ins>Quality attributes / Architectural characteristics</ins>  
________
##### #quality-attributes

#### _Knowledge sharing_  
> A Software architecture is the set of design decisions which, if made incorrectly, may cause your project to be cancelled.” (ROZANSKI; WOODS, 2011)

==Architecture is a set of Structures==: 
 - **Component-and-connectors structures (C&C):** describe how the runtime elements have behavior (component) and interaction (connectors). Components can be services, clients, servers, etc and connectors are the way of communication such as call return, pipes, process synchronization, etc.
 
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

 - **Module structures:** partition systems into implementation units, showing how a system is structured as set of code. Modules represent specific computational responsibility and it's the base of program team assignment. Modules are like classes, packages, layers, etc. Relations between modules follow the UML notation (uses, generalization (is a), and  is part of).
 
  Modules helps to answer questions like:
   - What is the primary functional responsibility assigned to each module?
   - What other software elements is a module allowed to use?
   - What other software does it actually use and depend on?
   - What modules are related to other modules by generalization or specialization (i.e., inheritance) relationships? 

  Useful Module structures
   - Decomposition structure: modules that are related to each other by the “is-a-submodule-of” relation.
   - Uses structure: units are related by the uses relation. One unit of software uses another if the correctness of the first requires the presence of a correctly functioning version of the second.
   - Layer structure: modules are layers and it's an abstraction that provide a set of services.
   - Class (or generalization) structure: modules are classes, and they are related through an “inherits-from” or “is-an-instance-of” relation.
   - Data model: describes the static information structure in terms of data entities and their relations.

 - **Allocation structure:** mapping from software structures to the system's non-software structure such as organization, development, test and execution environments. 
 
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
flowchart LR
	A[Request]
	B[Presentation]
	C[Logic]
	D[Accessor]
	E[Persistence]
	A -->B
	B -->C
	C -->D
	D -->E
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
#### MVP Model View Presenter
#### MVVM Model View ModelView
#### MVVM-C Model View ModelView
#### VIPER View Interactor Presenter Entity Router
https://medium.com/@smalam119/viper-design-pattern-for-ios-application-development-7a9703902af6



#### PoC Implementation
##### [WIP] [Code-repo](https://github.com/leonardopache/)

Examples to install / run / call:
- Install 
	`npm install`

Ref:
- ISBN 9780127323503 ch01.1
- ISBN 9781484279717 ch27
________
### <ins>Micro-kernel</ins>  
________
##### #micro-kernel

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
________
### <ins>SOA</ins>  
________
##### #soa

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
### <ins>Microservices</ins>  
________
##### #microservices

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

_____
### <ins>Event-Driven</ins>  
________
##### #event-driven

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
### <ins>Serverless</ins>  
________
##### #serverless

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
### <ins>Big Data</ins>  
________
##### #big-data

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

#### _Knowledge sharing_  
	[Definition] 

Microservices Architecture and Design:

Event-Driven Architecture:

Serveless Architecture:

Cloud Native Data Architectures:

#### PoC Implementation
##### [WIP] [Code-repo](https://github.com/leonardopache/)

_____
### <ins>Useful commands</ins>

##### #commands 

