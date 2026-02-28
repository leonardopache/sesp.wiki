## [Home](Home)
## [Data](Data)

> [!NOTE] Tools that provide a solution to manager and version the DB schema changes and data seed into different environments. 
> - [ ] [Mongock](#mongock)
> - [ ] [Liquibase](#liquibase)

##### What's the challenge we're tackling here?
Imagine a team working on a single microservice. This team operates in an agile environment, delivering incremental parts of the application. This simple microservice has one table where customer information will be stored, and for the next four sprints, new fields and relations will be added to the database. So, how can the team keep the database changes related to the code changes?
The straightforward approach is for the developer responsible for implementing the functionality that changes the database schema to provide a script file with the changes. Before deployment, this script is applied to the environment. However, what if the developer doesn't have access to higher environments to execute the script? Or if the team wants to eliminate user actions during deployment? This is where tools like Mongock, Liquibase, or Flyway can be helpful.
### <ins>Mongock</ins>  
________
##### #mongock
![mongock-img](https://docs.mongock.io/images/mongock-logo-with-title.jpg)
#### _Knowledge sharing_  
From the [Mongock page](https://docs.mongock.io/): "Mongock is a Java-based migration tool that empowers developers to execute safer migrations during the application deployment process, seamlessly integrating code and data changes. Initially crafted for MongoDB data migrations, it continues to evolve, aiming to offer a broader range of database compatibility."
As described by the creator, a few key points deserve attention:
- It is a migration tool, it's more to migrate and manage on runtime;
- Was designed for MongoDB, so has higher compatibility with NoSQL databases;
- Executes migrations during deployment, with personal experience suggesting it could even happen during application startup.
- Built on Java.

Upon using this tool, I found its forte to lie in efficiently implementing data migration from A to B, rather than managing overall database changes. This is entirely acceptable, especially considering its focus on NoSQL, where the database structure differs significantly from SQL (documents, not tables). It works exceptionally well for seeding relevant data and enjoys robust support when integrated with Spring. One minor drawback I observed is that configuring MongoDB in a reactive manner can be a bit more complex.

![tech-overview](https://docs.mongock.io/images/technical-overview-diagram-User%20HLD.jpg)
#### PoC SpringBoot + MongoDB (no reactive)
Springboot with `spring-boot-starter-data-mongodb` dependency. 
##### Configuration:
_Add the library to the pom.xml_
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

_Add the property into application.properties_
```
mongock.migration-scan-package=com.example.mongodb.mongock.migration
```

_Application implementation_
With Spring we can use annotations to access the mongock and define the implementation
- Add the annotation `@EnableMongock` in the main class
- in the package defined on application.properties `mongock.migration-scan-package`  add the execution class, responsible for implement the db migration
```java
/* Execution class sample to add a new registry into db. */
@Log4j2  
@ChangeUnit(id="customer-initializer", order = "001", author = "myself")  
public class CustomerInitialization {  
    @BeforeExecution  
    public void beforeExecution(MongoTemplate mongoTemplate) {  
        log.info("######### BeforeExecution!!!");  
    }  
    @RollbackBeforeExecution  
    public void rollbackBeforeExecution(MongoTemplate mongoTemplate) {  
        log.info("######### Rollback - BeforeExecution!!!");  
    }  
    @Execution  
    public void execution(CustomerRepository repository) {  
        log.info("######### Initialize data!!!");  
        List<Customer> customerFlux = Arrays.asList("Madhura", "Josh", "Olga").stream()  
                .map(Customer::new)  
                .map(repository::save)  
                .toList();  
        log.info(customerFlux);  
    }
    // This isn't a good rollback :o
    @RollbackExecution  
    public void rollbackExecution(CustomerRepository repository) {  
        log.info("######### Rollback Execution!!!");  
        repository.deleteAll();  
    }  
}
```

_Console log at startup_
```
: Starting service [Tomcat]
: LiveReload server is running on port 35729
: Mongock runner COMMUNITY version[5.2.4]
: Property transaction-enabled not provided and is unknown if driver is transactionable. BY DEFAULT MONGOCK WILL RUN IN NO-TRANSACTION MODE.
: Started MongodbApplication in 1.159 seconds (process running for 1.418)
: Mongock trying to acquire the lock
: Mongock acquired the lock until: Mon Jan 22 16:34:59 CET 2024
: Starting mongock lock daemon...
: Mongock starting the system update execution id[2024-01-22T16:33:59.483954-451]...
: method[io.mongock.runner.core.executor.system.changes.SystemChangeUnit00001] with arguments: []
: method[beforeExecution] with arguments: [io.mongock.driver.mongodb.springdata.v4.SpringDataMongoV4ChangeEntryRepository]
: APPLIED - {"id"="system-change-00001_before", "type"="before-execution", "author"="mongock", "class"="SystemChangeUnit00001", "method"="beforeExecution"}
: method[execution] with arguments: [io.mongock.driver.mongodb.springdata.v4.SpringDataMongoV4ChangeEntryRepository]
: APPLIED - {"id"="system-change-00001", "type"="execution", "author"="mongock", "class"="SystemChangeUnit00001", "method"="execution"}
: Mongock waiting to release the lock
: Mongock releasing the lock
: Mongock released the lock
: Mongock has finished the system update execution
: Mongock trying to acquire the lock
: Mongock acquired the lock until: Mon Jan 22 16:34:59 CET 2024
: Starting mongock lock daemon...
: Mongock starting the data migration sequence id[2024-01-22T16:33:59.483954-451]...
: method[com.example.mongodb.mongock.migration.CustomerInitialization] with arguments: []
: method[beforeExecution] with arguments: [org.springframework.data.mongodb.core.MongoTemplate]
: ######### BeforeExecution!!!
: APPLIED - {"id"="customer-initializer_before", "type"="before-execution", "author"="myself", "class"="CustomerInitialization", "method"="beforeExecution"}
: method[execution] with arguments: [jdk.proxy3.$Proxy72]
: ######### Initialize data!!!
: [Customer(id=65ae8ae702e8fc7cb47a8e06, name=Madhura), Customer(id=65ae8ae702e8fc7cb47a8e07, name=Josh), Customer(id=65ae8ae702e8fc7cb47a8e08, name=Olga)]
: APPLIED - {"id"="customer-initializer", "type"="execution", "author"="myself", "class"="CustomerInitialization", "method"="execution"}
: Mongock waiting to release the lock
: Mongock releasing the lock
: Mongock released the lock
: Mongock has finished
: Cancelled mongock lock daemon
: Cancelled mongock lock daemon
```
From the log is possible to see that Mongock work in two steps 
1 -  MONGOCK lock management documents `mongockChangeLog` and `mongockLock` to verify is the changes was executed and save this change log
2 - MONGOCK lock documents to apply changes
##### [code-repo](https://github.com/leonardopache/jvm_based/tree/master/springboot/mongock)
Examples to install / run / call:
- docker-mongodb
	`docker run --name some-mongo -d mongo:tag`

- maven build and run
	`mvn clean install`
	`mvn spring-boot:run -Dspring-boot.run.jvmArguments='-Dserver.port=8081'`

_____
### <ins>Liquibase</ins>  
________
##### #liquibase

![liquibase](https://www.liquibase.org/wp-content/themes/liquibase/assets/img/logo-org.svg)
#### _Knowledge sharing_  
Addressing the Database Changes Challenge: A Liquibase Perspective.
In the realm of solving the problems with database changes and seamless migration across higher environments, Liquibase emerges as an open-source options.
According to [Liquibase.com](https://docs.liquibase.com/home.html), Liquibase serves as a versatile tool, providing a streamlined approach for those engaged in the application release process. Its key objectives are to eliminate errors and delays during database releases, facilitate the deployment and rollback of changes for specific versions without requiring intricate knowledge of past deployments, and ensure that database and application changes are perpetually synchronized.
##### Utilizing Liquibase
Liquibase's has flexibility through its multiple methods. It offers a CLI application, Framework dependencies, and integrates seamlessly with tools like Maven or Ant. It can also embed into popular build tools like Jenkins and Azure DevOps. The goal is to cater to diverse needs, presenting three fundamental ways to handle database changes:
- Automatic deployment, using the dependency of Liquibase and the integration with the Framework (Spring) the execution is done during the application startup. 
- Manual Deployment, with task's in Maven or Ant the updates can be trigger on demand in a build process. This also can be used to reduce downtime, the task will be run while the application still running.
- Executing SQL, CLI and builder task's interfaces (mvn, ant) also provide an way to take much more care about is executed. updateSQL Monde will show the output of what was the update, this mode will show the SQL in the change log and the SQL to keep the DATABASECHANGELOG update, the person responsible to execute has to inspect and execute the SQL's. 
These methods can be combined based on unique environmental needs. Originally tailored for SQL databases, Liquibase has evolved to support NoSQL, evident in the [MongoDB extension](https://contribute.liquibase.com/extensions-integrations/directory/database-tutorials/mongodb/).
###### Insights into Liquibase Structure
For those delving deeper into Liquibase's inner workings, two critical components are worth noting:
- **DATABASECHANGELOGLOCK:** This table ensures that only one instance of Liquibase runs at a time, even when several servers start simultaneously.    
- **DATABASECHANGELOG:** This table records all executed changes, acting as a safeguard against script reruns. It also aids in defining rollback points and facilitates various administrative actions.

######  Additional Resources
For those eager to master the art of Liquibase, there are abundant resources available:
- [Liquibase University](https://learn.liquibase.com/): Dive into comprehensive courses.
- [Liquibase Docs](https://docs.liquibase.com/start/home.html): Explore detailed documentation.
- [Commands](https://docs.liquibase.com/commands/home.html): Get acquainted with the plethora of commands at your disposal.
#### Configuration
###### CLI
 - Start PostgreSQL on Docker:
```sh
docker run \
    --name myPostgresDb \
    -p 5455:5432 \
    -e POSTGRES_USER=postgresUser \
    -e POSTGRES_PASSWORD=postgresPW \
    -e POSTGRES_DB=postgresDB \
    -d postgres
```
 - Install CLI 
```sh
brew install liquibase
#verify version
liquibase --version
```
 - Configuration of CLI
```sh
#For testin is possible to start H2DB in memory 
liquibase init start-h2
#For real DB create a liquibase.properties with init project and follow the interactive mode.
liquibase init project 
# Setup new liquibase.properties, flowfile, and sample changelog? Enter (Y)es with defaults, yes with (C)ustomization, or (N)o. [Y]:
# Enter a relative path to desired project directory [./]:
# Enter name for defaults file to be created or (s)kip [liquibase.properties]:
# Enter the JDBC url without username or password to be used (What is a JDBC url? <url>) [jdbc:h2:tcp://localhost:9090/mem:dev]:
# Enter username to connect to JDBC url [dbuser]:
# Enter password to connect to JDBC url [letmein]:
# Setting up new Liquibase project in ....
```
 - Create changeLog
./create-db.xml
```xml
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"  
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.8.xsd">  
    <changeSet author="leo" id="create-table-samples">  
        <createTable tableName="samples">  
            <column name="id" type="UUID" defaultOnNull="true" defaultValue="gen_random_uuid()">  
                <constraints primaryKey="true" primaryKeyName="sample_pkey"/>  
            </column>            
            <column name="name" type="VARCHAR(255)"/>  
            <column name="status" type="VARCHAR(255)"/>  
        </createTable>    
	</changeSet>
</databaseChangeLog>
```
  ./init-data.xml
```xml
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"  
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.8.xsd">  
    <changeSet author="myself" id="insert-samples">  
        <insert tableName="samples">  
            <column name="name" value="Neo"/>  
            <column name="status" value="ACTIVE"/>  
        </insert>        
        <insert tableName="samples">  
            <column name="name" value="Trinity"/>  
            <column name="status" value="ACTIVE"/>  
        </insert>        
        <insert tableName="samples">  
            <column name="name" value="Morpheus"/>  
            <column name="status" value="ACTIVE"/>  
        </insert>    
	</changeSet>  
</databaseChangeLog>
```
 - Validate - Update
```sh
# Validate command
liquibase validate --changelog-file=create-db.xml

# Update command 
liquibase update --changelog-file=create-db.xml

# to show history of changes applied
liquibase history
+---------------+-------------------+----------------+------------------+----------------------+-----+
| Deployment ID | Update Date       | Changelog Path | Changeset Author | Changeset ID         | Tag |
+---------------+-------------------+----------------+------------------+----------------------+-----+
| 6177756536    | 1/25/24, 11:15 AM | create-db.xml  | leo              | create-table-samples |     |
+---------------+-------------------+----------------+------------------+----------------------+-----+
```
---
###### Maven Plugin [code-repo](https://github.com/leonardopache/jvm_based/tree/master/mvn-liquibase-plugin)
 - Start PostgreSQL on Docker:
```sh
docker run \
    --name myPostgresDb \
    -p 5455:5432 \
    -e POSTGRES_USER=postgresUser \
    -e POSTGRES_PASSWORD=postgresPW \
    -e POSTGRES_DB=postgresDB \
    -d postgres
```
 - Create Java project
```sh
mvn archetype:generate -DgroupId=com.test.liquibase -DartifactId=mvn-liquibase-plugin -DarchetypeArtifactId=maven-archetype-quickstart
cd mvn-liquibase-plugin
mvn clean install -U
java -cp target/mvn-liquibase-plugin-1.0-SNAPSHOT.jar com.test.liquibase.App
# Hello World!
```
 - Configuration of Maven dependencies
```xml
<properties>
    <liquibase-maven-plugin.version>4.25.1</liquibase-maven-plugin.version>
    <org.postgres.version>42.6.0</org.postgres.version>
</properties>

<!-- LIQUIBASE using manual maven command -->
<plugin>
<groupId>org.liquibase</groupId>
<artifactId>liquibase-maven-plugin</artifactId>
<version>${liquibase-maven-plugin.version}</version>
<configuration>
    <propertyFile>liquibase.properties</propertyFile>
</configuration>
<executions>
    <!-- Execute validation during the process-resources maven phase -->
    <execution>
        <phase>process-resources</phase>
        <goals>
            <goal>validate</goal>
        </goals>
    </execution>
</executions>
<dependencies>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>${org.postgres.version}</version>
    </dependency>
</dependencies>
</plugin>
```
 - Create changeLog
```sh
# Create the xml files with the changeSet 
# Configure liquibase.properties into resource folder with:

#liquibase.properties
changeLogFile=db/master.xml  
url=jdbc:postgresql://localhost:5455/postgresDB  
username=  
password=
```
 - Validate - Update
```sh
# validation during the maven install
mvn clean install

# update manual with maven
mvn liquibase:update
```
- Resources structure:
```
├── pom.xml
└── src
    └── main
        └── resources
            ├── db
            │   ├── initial-data.xml
            │   ├── initial-structure.xml
            │   └── master.xml
            └── liquibase.properties
```
---
###### R2DBC or JDBC [code-repo](https://github.com/leonardopache/jvm_based/tree/master/springboot/_reactive/liquibase-postgres-r2dbc)
 - Start PostgreSQL on Docker:
```sh
docker run \
    --name myPostgresDb \
    -p 5455:5432 \
    -e POSTGRES_USER=postgresUser \
    -e POSTGRES_PASSWORD=postgresPW \
    -e POSTGRES_DB=postgresDB \
    -d postgres
```
 - Create Spring boot Reactive project
```xml
<dependency>  
   <groupId>org.springframework.boot</groupId>  
   <artifactId>spring-boot-starter-data-r2dbc</artifactId>  
</dependency>
<dependency>  
   <groupId>org.postgresql</groupId>  
   <artifactId>r2dbc-postgresql</artifactId>  
</dependency>
```
 - Configuration of Maven dependencies
```xml
<!-- LIQUIBASE -->  
<dependency>  
   <groupId>org.liquibase</groupId>  
   <artifactId>liquibase-core</artifactId>  
   <version>4.18.0</version>  
</dependency>  
<dependency>  
   <groupId>org.postgresql</groupId>  
   <artifactId>postgresql</artifactId>  
</dependency>
```
 - Create changeLog
resources/db/master.xml
```xml
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"  
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.8.xsd">  
  
    <include file="initial-structure.xml" relativeToChangelogFile="true" context="schema"/>  
    <include file="initial-data.xml" relativeToChangelogFile="true" context="data"/>  
</databaseChangeLog>
```
  resources/db/initial-structure.xml
```xml
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"  
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.8.xsd">  
    <changeSet author="leo" id="create-table-samples">  
        <createTable tableName="samples">  
            <column name="id" type="UUID" defaultOnNull="true" defaultValue="gen_random_uuid()">  
                <constraints primaryKey="true" primaryKeyName="sample_pkey"/>  
            </column>            
            <column name="name" type="VARCHAR(255)"/>  
            <column name="status" type="VARCHAR(255)"/>  
        </createTable>    
	</changeSet>
</databaseChangeLog>
```
  resources/db/initial-data.xml
```xml
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog"  
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.8.xsd">  
    <changeSet author="myself" id="insert-samples">  
        <insert tableName="samples">  
            <column name="name" value="Neo"/>  
            <column name="status" value="ACTIVE"/>  
        </insert>        
        <insert tableName="samples">  
            <column name="name" value="Trinity"/>  
            <column name="status" value="ACTIVE"/>  
        </insert>        
        <insert tableName="samples">  
            <column name="name" value="Morpheus"/>  
            <column name="status" value="ACTIVE"/>  
        </insert>    
	</changeSet>  
</databaseChangeLog>
```
 - Update on Startup
```Java
//Spring will take care of it with this properties in the application.properties
//#Liquibase  
spring.liquibase.change-log=classpath:db/master.xml  
spring.liquibase.url=jdbc:postgresql://localhost:5455/postgresDB  
spring.liquibase.user=postgresUser  
spring.liquibase.password=postgresPW  
```
- Resources structure:
```sh
├── pom.xml
└── src
    └── main
       └── resources
           ├── application.properties
           └── db
               ├── initial-data.xml
               ├── initial-structure.xml
               └── master.xml


```
---
###### MongoDB / [code-repo](https://github.com/leonardopache/jvm_based/tree/master/springboot/_reactive/liquibase-mongo)
More examples on [liquibase-mongodb](https://github.com/liquibase/liquibase-mongodb) 
 - Start MongoDB on Docker
 ```sh
docker run \
    --name myMongoDb \
    -p 17017:27017 \
    -d mongo:latest
```
 - Create Spring boot project
```xml
...
<!-- Springboot dependency -->
<dependency>  
    <groupId>org.springframework.boot</groupId>  
    <artifactId>spring-boot-starter-data-mongodb</artifactId>  
</dependency>
...
```
 - Configuration of Maven dependencies
```xml
<liquibase-mongo-ext.version>4.24.0</liquibase-mongo-ext.version>
...
<!-- LIQUIBASE -->  
<dependency>  
	<groupId>org.liquibase.ext</groupId>  
	<artifactId>liquibase-mongodb</artifactId>  
	<version>${liquibase-mongo-ext.version}</version>  
	<exclusions>
		<exclusion>
			<groupId>org.liquibase</groupId>
			<artifactId>liquibase-core</artifactId>
		</exclusion>
	</exclusions>
</dependency>
<dependency>
	<groupId>org.liquibase</groupId>  
	<artifactId>liquibase-core</artifactId>  
	<version>${liquibase-mongo-ext.version}</version>  
</dependency>
...
``` 
 - Create changeLog
  resources/db-json/master.json
```json
{  
  "databaseChangeLog": [  
    {  
      "include": {  
        "file": "db-json/00_initial-data.json"  
      }  
    }  
  ]  
}
```
  resources/db-json/00_initial-data.json
```json
{  
  "databaseChangeLog": [  
    {  
      "changeSet": {  
        "id": "insert-customers",  
        "author": "marquesle",  
        "comment": "Insert base customer",  
        "changes": [  
          {  
            "insertMany": {  
              "collectionName": "customers",  
              "documents": {  
                "$rawJson": [  
                  {  
                    "name": "Akito"  
                  },  
                  {  
                    "name": "Otika"  
                  }  
                ]  
              }  
            }  
          }  
        ]  
      }  
    }
  ]  
}
```
 - Update on Startup
```Java
@Configuration  
@Slf4j  
public class LiquibaseMongoDBConfig {  
    @Value("${spring.data.mongodb.uri}")  //mongodb://localhost:17017/liquibase-db
    private String connectionUrl;  
  
	@Value("${changeLogFile}")  //db-json/master.json
    private String changeLogFile;  
  
    /** Execute the update when start the application. > v.4.21 **/    
    @Bean  
    public CommandResults liquibaseUpdate() {  
        try {  
            return new CommandScope("update")  
				.addArgumentValue(UpdateCommandStep.CHANGELOG_FILE_ARG, changeLogFile)  
				.addArgumentValue(DbUrlConnectionCommandStep.URL_ARG, connectionUrl)  
				.execute();  
        } catch (LiquibaseException e) {  
            log.error("error running liquibase {}", e.getMessage());  
            throw new RuntimeException(e);
        }  
    }  
}
```
- Resources structure:
```sh
├── pom.xml
└── src
    └── main
       └── resources
           ├── application.properties
           └── db-json
               ├── 00_initial-data.json
               └── master.json


```
____
