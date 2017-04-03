# Welcome to the microservice-catalog-frontend wiki!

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
