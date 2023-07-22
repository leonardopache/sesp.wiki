> [!NOTE] PoC for React framework 
> - [ ] [CSS Architecture](#css-architecture)
> - [ ] [Modular Architecture](#modular-architecture)
> - [ ] [Micro FE's](#micro-fes)
> - [ ] [SSR Server Side Rendered application](#ssr-react)
> - [ ] [Serverless Computing](#serveless-react)
> - [ ] [Progressive Web Apps (PWA) application](#pwa-app)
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
	```mermaid
	graph LR 
		id1([ACTION]) -->
		id2([REDUCER]) -->
		id3[(STORE)] -->
		id4([UI]) --> id1
	```
	
	**Action**: Property type needed to describe ***what*** is happening, content sent from application to store.
	```js
	const SET_USER = 'SET_USER'
	const setUser = user => ({
		type: SET_USER,
		payload: user,
	})
	```
	**Reducer**: Describe ***how*** the data is changed and transform. Receive an action as argument and usually are pure functions. 
	```js
	import { SET_USER } from '../actions';
	function user(state = {}, action ) {
		switch (action.type) {
			case SET_USER:
				return {
					... state, 
					user: action.payload
				}
			default: 
				return state
		}
	}
	```
	**Store**: Storage for all application states (single store per application) and it's updated by dispatchers.



##### API Implementationid1((Some text))

###### Movie list app with redux [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/sample-movie-modular)

Examples to call:
- run from root project folder `yarn install && yarn start`
- open browser  [http://localhost:3000](http://localhost:3000/)
_____

### <ins>Micro FE's</ins>  
________
##### #micro-fes

##### Libraries used
```sh

```

##### _Knowledge sharing_  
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
    **// /Package configuration**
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
    **// /about page**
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

Examples to call:
- 
###### Micro FE - Functions [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/microfront-with-iframes)

Examples to call:
- 
_____
### <ins>SSR Server Side Rendered application</ins>  
________
##### #ssr-react

##### Libraries used
```sh

```

##### _Knowledge sharing_  

##### API Implementation
###### APP-QWERT [Code-repo](https://github.com/leonardopache/java-script)

Examples to call:
- 
_____
### <ins>Serverless Computing</ins>  
________
##### #serveless-react

##### Libraries used
```sh

```

##### _Knowledge sharing_  

##### API Implementation
###### APP-QWERT [Code-repo](https://github.com/leonardopache/java-script)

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

##### API Implementation
###### APP-QWERT [Code-repo](https://github.com/leonardopache/java-script)

Examples to call:
- 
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

##### API Implementation
###### APP-QWERT [Code-repo](https://github.com/leonardopache/java-script)

Examples to call:
- 
_____
### <ins>SPA - Single Page Application</ins>  
________
##### #spa-react

##### Libraries used
```sh

```

##### _Knowledge sharing_  

##### API Implementation
###### dbmovies app [Code-repo](https://github.com/leonardopache/java-script/tree/main/react/spa-dbmovie-sample)

Examples to call:
- from app root folder run `npm start`
- open browser  [http://localhost:3000](http://localhost:3000/)
_____

### <ins>Useful commands</ins>
____
##### #commands 

Create React app
```sh
```

