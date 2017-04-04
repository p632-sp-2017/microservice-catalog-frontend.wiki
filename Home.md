# Microservice catalog Front-end Stack

## Disclaimer
This document defines the stack used by microservice-catalog team to build their front-end assets which includes JavaScript (React and Redux libraries), HTML, CSS, images, fonts and any other assets which are served to a client through the browser.  This is meant as a guide to help you get started with JavaScript development with React and Redux along with HTML and CSS.

## Developer Setup  
For our microservice-catalog front end application we have used "Boron" (v6) version of NodeJS and NPM. In order to install Node and NPM on a developer's machine we recommend the use of the [Node Version Manager (NVM)](https://github.com/creationix/nvm) or [NVM Windows](https://github.com/nodejs/node) depending on your operating system. This allows you to maintain multiple installations of NodeJS and switch between them if different projects use different versions.  We recommend using our local NPM repository for downloading and publishing dependencies.
For working with JavaScript and other front-end assets there are a number of very good editors available:  
### Visual Studio Code ### - Version 1.6 or higher is recommended.  Use this editor for front-end assets if your team does not have another preference.  
### IntelliJ IDEA - Version 16 or higher is recommended. This is a fairly pricey piece of software so it may not be worth the investment unless you are also using it for Java development.  
### Atom ### hfbdfbdfbdfbdfbdfbdfbdfbdfbfgnfn
### Sublime Text ###  

See the create-react-app README for instructions on how to set up syntax highlighting and linting in your editor of choice.  We recommend you select a tool and use it across your team to help keep consistent code formatting.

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
