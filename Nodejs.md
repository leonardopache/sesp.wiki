> [!NOTE] PoC for Nodejs acting as a backend API
> - [Rest API](#rest-api) 
> - [Websocket API](#websocket-api)
> - [WIP] [gRPC API](#grpc-api)
> - [WIP] [Oauth/JWT API security](#oauth-security)
> - [Useful Commands](#commands)


### <ins>Rest API</ins>  
________
##### #rest-api

#### Libraries used
```sh
npm i express --save
npm i body-parser 
npm i mongoose 
```

#### _Knowledge sharing_  
REST API Definition: 
	
Protocolo:
	

![](https://raw.githubusercontent.com/leonardopache/sesp/main/SESP/_files/Pasted%20image%2020230604170652.png)

#### API Implementation
##### Todo-list [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/rest-api/todo-list-api)
	API for management of Todo's
		 Version: 1.0.0
	/todos
		GET
		Summary: Read all Todos
		Responses:
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "status": "PENDING",
  "createdAt": "string",
  "updatedAt": "string"
}
```
		POST
		Summary: Create new Todo
		Body:
```json
{
  "title": "string",
  "description": "string",
  "status": "PENDING"
}
```
		Responses:
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "status": "PENDING",
  "createdAt": "string",
  "updatedAt": "string"
}
```
	/todos/{todoId}
		GET
		Summary: Read a single Todo
		Parameters:
			todoId: path
		Responses
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "status": "PENDING",
  "createdAt": "string",
  "updatedAt": "string"
}
```
		PUT
		Summary: Update a todo
		Parameters:
			todoId: path
		Body:
```json
{
  "title": "string",
  "description": "string",
  "status": "PENDING"
}
```
		Responses
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "status": "PENDING",
  "createdAt": "string",
  "updatedAt": "string"
}
```
		DELETE
		Summary: Delete a Todo
		Parameters:
			todoId: path
		Responses
```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "status": "PENDING",
  "createdAt": "string",
  "updatedAt": "string"
}
```

Examples to call:
- Create TODO
	`curl -d '{"title":"Todo1", "description":"My first TODO", "status": "PENDING"}' -H "Content-Type: application/json" -X POST http://localhost:3005/todos`

- Retrieve all TODO's
	`curl http://localhost:3005/todos/`

- Retrieve single TODO
	`curl http://localhost:3005/todos/_id`

- Update one TODO (PUT)
	`curl -d '{"status": "DONE"}' -H "Content-Type: application/json" -X PUT http://localhost:3005/todos/_id`

- Delete TODO
	`curl -X DELETE http://localhost:3005/todos/_id`


_____
### <ins>Websocket API</ins>
______
##### #websocket-api

#### libraries used
```sh
npm i express
npm i ws
```
#### _Knowledge sharing_  
Websocket:

> Websocket it's a protocol that provide *Full duplex and async* communication between client/server over TCP/IP.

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

#### API Implementation
- ##### echo-msg [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/)
 Libraries:
 ```
 ```
 How to Install/Run
 ```
 ```
 How to call
 ```
 ```
- ##### stock-server [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/)
 Libraries:
 ```
 ```
 How to Install/Run
 ```
 ```
 How to call
 ```
 ```
- ##### websocket-chat [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/)
 Libraries:
 ```
 ```
 How to Install/Run
 ```
 ```
 How to call
 ```
 ```
- ##### stomp-stock [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/)
 Libraries:
 ```
 ```
 How to Install/Run
 ```
 ```
 How to call
 ```
 ```

_____
### <ins>gRPC API</ins>
____
##### #grpc-api

#### libraries used
```sh
npm i 
```

#### _Knowledge sharing_  
#### API Implementation
##### [WIP]  [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/)
 Libraries:
 ```
 ```
 How to Install/Run
 ```
 ```
 How to call
 ```
 ```

____
### <ins>API Security oauth/JWT </ins>
___
##### #oauth-security

#### libraries used
```sh
npm i axios
```

#### _Knowledge sharing_  
##### JWT (Jason Web Token)
#### API definition
##### [WIP]  [Code-repo](https://github.com/leonardopache/java-script/tree/main/nodejs/)
 Libraries:
 ```
 ```
 How to Install/Run
 ```
 ```
 How to call
 ```
 ```


_____
### <ins>Useful commands</ins>
____
##### #commands 
#### -
Create node project
```sh
#init project
npm init 

# add debug mode with Nodemon
npm install -g nodemon
npm install --save-dev nodemon
nodemon [your node app]
```

Code of client API consumer
```js
npm i axios //install axios hybrid client based on promise

// GET 
const axios = require('axios');
getAllTodos();
async function getAllTodos() {
	try {
		const response = await axios.get(`${API_SERVER}/${ENDPOINT}`);
		console.log(response);
	} catch(error) {
		console.error(error);
	}
}
```

Using `process.env.VARIABLE_NAME` with React 
```js
/* For react project no lib is required if: 
* - Create .env filen at the root
* - Name the variable with prefix REACT_APP_varName=varValue
* - Get the value with process.env.REACT_APP_HELLO
*/
console.log(process.env.REACT_APP_HELLO);
```