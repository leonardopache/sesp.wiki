> [!NOTE] PoC for React framework 
> - [x] [CSS Architecture](#css-architecture)
> - [x] [Modular Architecture](#modular-architecture)
> - [x] [Micro FE's](#micro-fes)
> - [x] [SSR Server Side Rendered application](#ssr-react)
> - [x] [Serverless Computing](#serveless-react)
> - [x] [Progressive Web Apps (PWA) application](#pwa-app)
> - [ ] [Web Assembly](#web-assemply-app)
> - [ ] [Security](#fe-security)
> - [ ] [SPA - Single Page Application](#spa-react)
> - [ ] [Useful commands](#commands)


### <ins>CSS Architecture</ins>  
________
##### #css-architecture

##### Libraries used
 ```sh
```

##### _Knowledge sharing_  
- BEM: Block, Element & Modifier
	- It's only a style guide, how to organize the css name and/or structure
	
	Block: header / container / menu / checkbox input
	Element: menu or list item / head title
	Modifier: disabled / active / fixed / background color
	kebab-case for definition:
		block name_ _ element _ _ modifier

- OOCSS: Oriented Object css
	- CSS separation between Structure and Skin 
	Structure: width / height / padding / margins / orverflow
	Skin: color / background / font / shadow
	
- Functional CSS
	- Micro css classes to compose the elemento
	Frameworks:
	- Tachyons
	- Tailwind CSS
	- BassCSS
	samples: 
	``` css
	<div class="w-10 tl pa1">
		content here ...
	</div>
	```
	
- CSS in JS
	- CSS written in JavaScript files as functions and translated to components. CSS can actuate more dynamic based on parameters.
	```js
	import styled from 'styled-components'
	
	exports const Header = styled.header`
		background: black;
		color: red;
		font-size: 14px;
	`;
	
	// JSX
	<div>
		<Header>
			content of header here!
		</Header>
	</div>
	```
	Libraries:
	- React: styled-components / emotion
	- Vue: Vue-styled-components
	- Angular: (own implementation) Component Styles
	 
- CSS Pre-processors
	- Process in development time to generate final CSS with additional resources 
	Frameworks:
	- SASS 
	- LESS
	- Stylus

##### API Implementation
###### [not implemented]
 
_____

### <ins>Modular Architecture</ins>  
________
##### #modular-architecture

##### Libraries used
```sh
```

##### _Knowledge sharing_  
- Modular Architecture
	- how to structure the application that can be not framework related, scalable and support application evolution 
	
	Modules can be:
	- UI Components
		- buttons / menus / lists / headers / datepicker / etc.
	
	- Page Components
		- Home / About / List page / Configuration page / etc.
		
	- Application Routes
		- Identification of routes related to the module
		
	- API Client / Services
		- Decoupling of logic about API calls in the component. Single point between application and external API.
		
	- State Management
		- State sharing between components, Single Source of Truth. (Flux architecture)

	```mermaid
	graph TD
	A((fa:fa-users users)) --> B((fa:fa-network-wired app Routing))
	B --> C(module)
	B --> D(module)
	B --> E(module)
	C --> F[core]
	D --> F
	E --> F
	F --> G[fa:fa-server external API]
	
	```

- Flux
	- Flux is a pattern for managing how data flows through a React application.
	```mermaid
	graph LR 
	id1([ACTION]) -->
	id2([REDUCER]) -->
	id3[(STORE)] -->
	id4([UI]) --> id1
	```
	
	**Action**: Property type needed to describe ***what*** is happening, content sent from application to store.
	```js
	const SET_USER = 'SET_USER';
	const setUser = user => ({
		type: SET_USER,
		payload: user,
	});
	```
	**Reducer**: Describe ***how*** the data is changed and transform. Receive an action as argument and usually are pure functions. 
	```js
	import { SET_USER } from '../actions';
	
	function user(state = {}, action ) {
		switch (action.type) {
			case SET_USER:
				return {
					...state,
					user: action.payload,
				};
			default:
				return state;
			}
	};
	```
	**Store**: Storage for all application states (single store per application) and it's updated by dispatchers. *Single-source of truth*.
 
 Redux:
	 It's inspired in Flux pattern, not pure flux implementation, but provide the general principles of flux data update in different way.
	 Redux doesn't use dispatcher, use pure functions and the 3 principles of redux is:
		- Single source of truth - The global state of application is stored in an object tree within a single store;
		- State is ready-only property - The only way to change the state is to emit an action;
		- Changes are made with pure functions - To specify how the state tree is transformed by actions;
 
##### Implementation

###### Movie list app with redux [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/sample-movie-modular)
Examples to call:
- run from root project folder `yarn install && yarn start`
- open browser  [http://localhost:3000](http://localhost:3000/)

###### E-learning application (Final Project - Master Fullstack Engineering)  [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/e-learning_platform-main)
Examples to call:
- look into `CONTRIBUTING.md` file. 

_____

### <ins>Micro FE's</ins>  
________
##### #micro-fes

##### Libraries used
```sh
```

##### _Knowledge sharing_

>*''In short, micro frontends are all about slicing up big and scary things into smaller, more manageable pieces, and then being explicit about the dependencies between them. Our technology choices, our codebases, our teams, and our release processes should all be able to operate and evolve independently of each other, without excessive coordination.''*
> [Article about Micro FE's from Martin Fowler](https://martinfowler.com/articles/micro-frontends.html)

Benefits:
	- Incremental upgrades
	- Simple, decoupled codebases
	- Independent deployment
	- Autonomous teams

- Implementation with npm build project
    ```jsx
    {
     "name": “@my-project/main”,
     "version": "1.0.0",
     "description": “My amazing application",
     "dependencies": {
     “@my-project/frontend-1“: “1.0.0”,
     “@my-project/frontend-2“: “1.0.0”,
     “@my-project/frontend-3“: “1.0.0”,
     }
    }
    ```

- Integration with Javascript functions  
    ```jsx
    <!-- These scripts don't render anything immediately -->
     <!-- Instead they attach entry-point functions to `window` -->
     <script src="<https://browse.example.com/bundle.js>"></script>
     <script src="<https://order.example.com/bundle.js>"></script>
     <script src="<https://profile.example.com/bundle.js>"></script>
     <div id="micro-frontend-root"></div>
     <script type="text/javascript">
     // These global functions are attached to window by the above scripts
     const microFrontendsByRoute = {
     '/': window.renderBrowseRestaurants,
     '/order-food': window.renderOrderFood,
     '/user-profile': window.renderUserProfile,
     };
     const renderFunction = microFrontendsByRoute[window.location.pathname];
     // Having determined the entry-point function, we now call it,
     // giving it the ID of the element where it should render itself
     renderFunction('micro-frontend-root');
     </script>
    
    <!--Fonte: https://martinfowler.com/articles/micro-frontends.html-->
    ```

- Integration with web components
    ```jsx
    // /Package configuration**
    {
     "name": "@my-project/web-components",
     "version": "1.0.0",
     "description": "My amazing application",
     "dependencies": {
     "@my-project/about-micro-frontend": "1.0.0",
     "@my-project/products-micro-frontend": "1.0.0"
     }
    }
    ```

    ```jsx
    // /about page**
    <div id="container">
     <about-micro-frontend></about-micro-frontend>
    </div>
    // /products page
    <div id="container">
     <products-micro-frontend></products-micro-frontend>
    </div>
    ```

- Integration with iframes
    ```jsx
    // /about page
    <div id="container">
     <iframe src="<https://about.project.com>"></iframe>
    </div>
    // /products page
    <div id="container">
     <iframe src="<https://products.project.com>"></iframe>
    </div>
    ```

##### API Implementation
###### Micro FE - Iframes [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/microfront-with-iframes)
 
 Sample where one application `satellite` listen one message action from iframe `fragment-1` or `fragment-2`.
 
 Libraries used
```sh
iframe-message-proxy

# devDependencies
html-webpack-plugin
webpack
webpack-cli
webpack-dev-server
```

How to install / run / call:
- Read `README.md` file in root folder
- Open browser at `http://localhost:8000`

###### Micro FE - Functions [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/microfront-with-functions)
Complete description of this sample application [here](https://martinfowler.com/articles/micro-frontends.html#TheExampleInDetail)
Examples to call:
- Read `README.md` file in root folder
- Open browser at `http://localhost:3000`
_____
### <ins>SSR Server Side Rendered application</ins>  
________
##### #ssr-react

##### _Knowledge sharing_  
 Server side renderization of pages.

Benefits:
	SEO
	Performance and Time To Interactive (TTI)

NEXT.JS (SSR React)
 Routes system is based on folder structure (pages folder)
 ```sh 
	 pages/
	   |--- about.js
	   |--- contact.js
	   |___ index.js
	
	 pages/
	   |--- post/
		  |--- [postId].js
		  |___ [id]
			 |___ [commentId].js
	
	
	# translated internaly by the framework in routes
	curl my-app:8080/about
	curl my-app:8080/post/123
	curl my-app:8080/post/123/456
	 ```
 API convention for routes also based on folder structure (pages/api)
 ```sh 
	pages/api/
	   |___ posts.js
	   
	# translated internaly by the framework in routes
	curl my-app:8080/api/posts
	```
 .
 
Others: nest / nuxtjs / Gatsby

##### API Implementation
###### Nextjs Sample [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/next-sample-ssr)

Examples to call:
- curl http://localhost:3000
- cuthttp://localhost:3000/day
- curl http://localhost:3000/api/posts
_____
### <ins>Serverless Computing</ins>  
________
##### #serveless-react

##### Libraries used
```sh
```

##### _Knowledge sharing_  
	Possibility to execute function without the necessity of a server configured and running. At the end, a server will be available to execute the function but after the execution the server is shutdown. Imagine that every time that a function is called the provider is resmponsable of start the server, run the funtion and shutdow. 

Use cases:
- Serverless-side rendering, [link of sample](https://aws.amazon.com/blogs/compute/building-server-side-rendering-for-react-in-aws-lambda/)
- Web applications and API
- Real time streaming 
- Backend of IoT

Benefits:
- Reduce the cost because it is based on server execution.
- Supported by several program languages.
- Can be scalable as it's needed.


Providers of serverless computing
- AWS - Lambda
- Azure - Functions
- GCP - Cloud Functions
- Netlify - Functions 

##### API Implementation
###### [ WIP ]  [Code-repo](https://github.com/leonardopache/java-script)

Examples to call:
- 
_____
### <ins>Progressive Web Apps (PWA) application</ins>  
________
##### #pwa-app

##### Libraries used
```sh
```

##### _Knowledge sharing_  
	The intention of provide a stable experience as a native-like application in web application.

 **App Shell**: The minimal structure of HTML, CSS and JS for a Progressive Web Application, building fast, responsible and reliable web application. Native-like experience regardless of network conditions os device capabilities. 

	- Service Worker API: proxy betwween application and server
	- Cache API: storage app static file 
	- Fetch: HTTP call to the server / Service worker
	- Push Notifications: allow user interactions
	- Indexed DB: browser data structured
  
Use cases:
- Provide fast and reliable Web application

Benefits: [link](https://web.dev/progressive-web-apps/)
- Capable: 
- Reliable:
- Installable:

##### API Implementation
###### [ WIP ]  [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/pwa-example)

Examples to install / run / call:
- to run http-server in the root app folder  `npx http-server .` or `npm install http-server -g && http-server` [link](https://github.com/http-party/http-server)
- go to `http://localhost:8080/` 
- open Inspect mode of the browser, tab Application and looking for Service Workers. Turn offline and refresh the index page to see the custom page for offline. 

######  [Google sample of PWA](https://developers.google.com/codelabs/pwa-training/pwa03--going-offline#0)
 - Follow the document to run and play with the application PWA

_____
### <ins>Web Assembly</ins>  
________
##### #web-assemply-app

##### Libraries used
```sh

```

##### _Knowledge sharing_  

##### API Implementation
###### APP-QWERT [Code-repo](https://github.com/leonardopache/java-script)

Examples to call:
- 
_____
### <ins>Security</ins>  
________
##### #fe-security

##### Libraries used
```sh
```

##### _Knowledge sharing_  
 [OWASP](https://owasp.org/www-project-top-ten/) (Open Web Application Security Project)

Tools for development:
- Horusec: VScode extension
- npm audit:
- Verdaccio: 

Tools to monitoring and logging (real time monitoring)
- New Relic
- Sentry

##### API Implementation
###### [N.A.] 

_____
### <ins>SPA - Single Page Application</ins>  
________
##### #spa-react

##### _Knowledge sharing_ 
 SPA - [Single Page Applications](https://www.digitalclaritygroup.com/single-page-application-make-sense/) `A single page application, in the simplist of definition, is when a web page is built, well, as a single page.`
 The principle behind the SPA's is create a structure and the navigation of this page represent only the change of the content, not all the page is re-load at every click. After the render of first page, all successive clicks will change only a segment of this page, (the page is structured as a components). 
  ![](https://raw.githubusercontent.com/leonardopache/sesp/main/SESP/_files/spa-vs-webapp.jpeg)
 Advantages
    - More responsive, fluid user experience (after the initial page load).
    - Ability to use existing APIs.
    - Simpler development = faster go to market.
    - Enables offline access to content.
    - SPAs are easy to debug (with Chrome).
    - It’s easier to make a mobile application.
    - SPA can cache any local storage effectively.
    - SPA separates UI and data.

 Disadvantages
	- The speed of initial load can be slower than a site using a multi-page application (MPA) build.
	- Negative impact on SEO because pages are rended in the browser, and search engines prefer server-generated pages.
	- Some anomalies with going back to previous views/pages (back button).
	- Memory leaks can appear during long periods between page reloading.

 When to use
 - Frequently navigated pages;
 - More similarities than differences among pages;
 - Performance-critical pages;

##### API Implementation
###### dbmovies app [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/spa-dbmovie-sample)
 ##### Libraries used
```sh
npm i axios styled-components 
```

 How to Install/Run
 ```sh
 // Create file .env based on the template (.env-template)
 npm i && npm run start
 ```
 How to call
  Browser http://localhost:3000/

_____

### <ins>Useful commands</ins>
____
##### #commands 

Create React app:
```sh
```

Create Vue app:
```sh
```
