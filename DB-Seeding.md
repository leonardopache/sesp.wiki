> [!NOTE] Tools that provide a solution to manager and version the DB schema changes and data seed into different environments. 
> - [ ] [Mongock](#mongock)
> - [ ] [Liquibase](#liquibase)
> - [ ] [Useful information](#commands)

##### What is the problem to solve? 
Imagine a team working in a single microservice, this team is working in an agile environment to delivery incremental parts of the application. This simple microservices has one table where the customer information will be stored and for the next four sprints new fields and relations will be added to the database. So how to keep the db changes related with the code changes? The easy way: The developer responsible for implement the functionality that changes the db schema provide a script file with the changes and before deploy apply this script into the environment. But if he doesn't have access to higher environments to execute the script? or If the team wants to remove the user actions during a deployment? Here is where these tools (Mongock or Liquibase or Flyway) can help.

### <ins>Mongock</ins>  
________
##### #mongock

#### _Knowledge sharing_  
From [Mongock page](https://docs.mongock.io/): "Is a Java based migration tool. It allows developers to execute safer migrations during the Application deployment process as code and data changes are shipped together. It was originally designed for MongoDB data migrations and is evolving to provide a wider suite of database compatibility." 
As the creator description a couple of points to take in consideration: 
- It is a migration tool, it's more to migrate and manage on runtime;
- Was designed for MongoDB, so has higher compatibility with NoSQL db;
- Execute the migration during the deployment, for my experience it could during the application startup;
- It is Java based; 
When using this tool I really felt like this tool is for implement migration data from A to B and not manage the DB changes, what is complete acceptable as it's for NoSQL and the db structure is complete different then SQL, document aren't tables. It's complete fine to use only for seed some relevant data. Als it has a great support working with Spring. The negative point for mongoDB reactive the configuration is a little more complex. 
#### PoC SpringBoot + MongoDB (no reactive)
Springboot with `spring-boot-starter-data-mongodb` dependency. 
##### Configuration
Add the library to the pom.xml
```xml
<dependency>  
   <groupId>io.mongock</groupId>  
   <artifactId>mongock-bom</artifactId>  
   <version>5.2.4</version>  
   <type>pom</type>  
</dependency>  
<dependency>  
   <groupId>io.mongock</groupId>  
   <artifactId>mongock-springboot-v3</artifactId>  
   <version>5.2.4</version>  
</dependency>  
<!-- MONGODB DRIVER -->  
<dependency>  
   <groupId>io.mongock</groupId>  
   <artifactId>mongodb-springdata-v4-driver</artifactId>  
   <version>5.2.4</version>  
</dependency>
```
Add the property into application.properties 
```
mongock.migration-scan-package=com.example.mongodb.mongock.migration
```
##### [WIP] [Code-repo](https://github.com/leonardopache/)

Examples to install / run / call:
- Install 
	`npm install`

_____
### <ins>Liquibase</ins>  
________
##### #liquibase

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

