Welcome to the microservice-catalog-frontend wiki!

The IDE used for frontend is Atom. The following are the softwares needed to be installed for the project.

1) To install Node
    
   For MacOS Users:
        1) brew update
	2) brew install node
					
   For Windows Users:
   
   Step 1:
   Open the official page for Node.js downloads and download Node.js for Windows by clicking the "Windows Installer" 
   option. Here is the link for the official page: https://nodejs.org/en/ 

   Step 2:
   Run the downloaded Node.js .msi Installer - including accepting the license, selecting the destination, and 
   authenticating for the install.
   This requires Administrator privileges, and you may need to authenticate

   Step 3:					
   To ensure Node.js has been installed, 
       run node -v in your terminal - you should get something like v6.9.5

   Step 4:
   Update your version of npm with 
	npm install npm --global /* Update the `npm` CLI client */
	This requires Administrator privileges, and you may need to authenticate
	
   This would install Node.js

2) Install Yarn

   Mac Users:
       1. brew install yarn


3) Developing a React application:

   Create-React-App can be used to build react applications. It sets up the required development environment.
   
   To Install create react app

   1. yarn install create-react-app
   
   To Create a new React project and run it:

   2. create-react-app <project name>

      cd <project name>

      cd src/main/app

      yarn install

      yarn start

