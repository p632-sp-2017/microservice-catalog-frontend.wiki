# Microservice catalog Front-end Stack

## Disclaimer
This document defines the stack used by microservice-catalog team to build their front-end assets which includes **JavaScript (React and Redux libraries), HTML, CSS, images, fonts and any other assets** which are served to a client through the browser.  This is meant as a guide to help you get started with JavaScript development with React and Redux along with HTML and CSS.

## Developer Setup  
For our microservice-catalog front end application we have used "Boron" (v6) version of **NodeJS** and **NPM**. In order to install Node and NPM on a developer's machine we recommend the use of the [Node Version Manager (NVM)](https://github.com/creationix/nvm) or [NVM Windows](https://github.com/nodejs/node) depending on your operating system. This allows you to maintain multiple installations of NodeJS and switch between them if different projects use different versions.  We recommend using our local [microservice-catalog-frontend](https://github.com/p632-sp-2017/microservice-catalog-frontend/wiki/Microservice-catalog-frontend-Repository) repository for downloading and publishing dependencies.  
For working with JavaScript and other front-end assets there are a number of very good editors available:  
**Visual Studio Code** - Version 1.6 or higher is recommended.  Use this editor for front-end assets if your team does not have another preference.  
**IntelliJ IDEA** - Version 16 or higher is recommended. This is a fairly pricey piece of software so it may not be worth the investment unless you are also using it for Java development.  
**Atom**   
**Sublime Text**

See the [create-react-app README](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md) for instructions on how to set up syntax highlighting and linting in your editor of choice.  We recommend you select a tool and use it across your team to help keep consistent code formatting.

## Getting Started  
Any new project should be initialized with the [create-react-app](https://github.com/facebookincubator/create-react-app) project.  This tool supplies reasonable defaults for building, testing and packaging front-end assets in a usable way and greatly decreases the setup time involved on a new project.  After going through the Developer Setup you can follow the [Getting Started](https://github.com/facebookincubator/create-react-app#getting-started) guide from that project to create your project's skeleton.  This configures the following (see the [project's README](https://github.com/facebookincubator/create-react-app#why-use-this)):  
React, JSX, ES6, and Flow syntax support.  
Language extras beyond ES6 like the object spread operator.  
A dev server that lints for common errors.  
Import CSS and image files directly from JavaScript.  
Autoprefixed CSS, so you don’t need -webkit or other prefixes.  
A build script to bundle JS, CSS, and images for production, with sourcemaps.  
JavaScript testing support with Jest  

## JavaScript Dependencies
NPM uses a file named package.json as a manifest of the various dependencies your project needs in order to function.  Dependencies declared in the package.json should be explicit; do not use ~, ^, or * versions in the interest of maintaining stable builds. The following are some common JavaScript packages which could be considered for use in your projects.  
***
## Recommended Packages
The following are recommended packages which should be useful in nearly any project.  
**[babel-polyfill](https://www.npmjs.com/package/babel-polyfill)** provides polyfills for Promises and other ES2015 language features. This should be included in any project which uses ES2015 to avoid cross-browser compatibility issues.    
**[React](https://www.npmjs.com/package/react)** (15.x or later)    
**Redux** - Preferred library for managing state in React components.  
**react-redux** provides bindings to allow you to use Redux with React components.  
**whatwg-fetch** provides polyfills to ensure cross-browser support for the fetch API which is the preferred mechanism for making AJAX requests.    

## Vetted Packages
These packages have been used on multiple projects and are useful if you need to use them in your projects.
**Enzyme** provides extended testing functionality for React components.  This should be preferred over using the testing tools provided from the React project directly.  
**ESDoc** is useful for generating documentation for React components and JavaScript.It also allows you to measure documentation coverage for JavaScript code.  
**esdoc-es7-plugin** provides support for ESDoc to understand ES2016 code.  
**Lodash (v4.x or later)** provides modular functions which extend the JavaScript language in useful ways. A decent number of the functions contained here are being replaced by ES2015/ES2016 code so make sure you actually need this package before using it.  
**Moment** provides useful functions for working with dates and times.  
**React Router** supports client-side routing for views built with React.    
**React Router Redux** is also useful if you are using Redux and want to synchronize your routing state to a store.  
Redux middleware can be useful to chain operations, perform asynchronous operations and other useful things:
redux-actions provides Flux standard action creators.    
redux-promise allows your action creators to return a promise so the action is not dispatched until the promise is fulfilled.  
redux-thunk allows your action creators to return functions which can be useful for chaining multiple actions.  
Redux Form allows you to store a form's state with Redux and provides lifecycle methods for tying in operations like form validation.  
RxJS (5.0.x or later) provides reactive extensions for JavaScript.  


## JavaScript Testing
The create-react-app README and Redux testing page are two great sources for examples and desriptions of how to get started testing your React and Redux components. The default test runner is Jest and uses jsdom to provide some objects which you might need from a normal browser environment.  In addition to the dependencies listed above for your application code we also recommend the following to assist with testing:  
deep-freeze allows you to freeze objects and an error will be thrown if the object is mutated.  This is useful for ensuring a function does not have any side effects.
Enzyme provides extended testing functionality for React components.  This should be preferred over using the testing tools provided from the React project directly.
Jest is also the preferred assertion library but there are some others worth mentioning if you prefer them:
chai
expect
sinon
Nock can be used to mock HTTP calls to a server.
redux-mock-store can be useful for testing Redux action creators and middleware.
CSS Dependencies
We recommend importing CSS dependencies just like a JavaScript module through NPM.  Once imported into your project CSS files can be imported with the usual ES2015 module syntax (e.g. "import 'bootstrap/dist/css/bootstrap.css'").  The following are recommended CSS packages for styling your application in a consistent way:
Bootstrap provides a common set of UI components for building a modern front-end.  Bootstrap adopts a mobile-first design philosophy and provides a flexible grid-based layout system. It is one of the most active projects on GitHub and has seen widespread adoption.
react-bootstrap provides Bootstrap-styled React components
Font Awesome provides a set of font-based icons.
react-fontawesome provides a React component for using Font Awesome icons

The following are the softwares or libraries needed to be installed for the project.

### 1) To install Node JS
    
   For MacOS Users:  
        *  brew update  
	*  brew install node
					
   For Windows Users:
   
   * Open the official page for Node.js downloads and download Node.js for Windows by clicking the "Windows Installer" 
   option. You can find the link for downloading Node.js by clicking [here](https://nodejs.org/en/download/)

   * Run the downloaded Node.js .msi Installer for the appropriate windows version (32 or 64 bit) - including accepting the license, selecting the destination, and authenticating for the install. This requires Administrator privileges, and you may need to authenticate
		
   * To ensure Node.js has been installed, 
        run node -v in your terminal - you should get something like v6.9.5

   * Update your version of npm with 
	npm install npm --global /* Updates the `npm` CLI client */
	This requires Administrator privileges, and you may need to authenticate
	
   ### This would install Node.js

2) Install Yarn

   Mac Users:
       1. brew install yarn

   Windows Users:


3) Developing a React application:

   Create-React-App can be used to build react applications. It sets up the required development environment.
   
   To Install create react app

   1. yarn install create-react-app
   
   To Create a new React project and run it:

   2. create-react-app microServiceReactApplication

      cd microServiceReactApplication

      cd src/main/app

      yarn install

      yarn start

4) Developing a Java Spring Boot application and integrating it with React application.

   Create a Java Spring boot application using Spring Tool Suite or Eclipse. Add all the dependencies present in     pom.xml of microservice-catalog-frontend.

   Place the entire ‘app’ folder of microServiceReactApplication in the ‘src/main’ of Spring Boot Application.

   Go to microservice-catalog-frontend/src/main/resources/application.properties and configure the server port and specify zuul properties.
