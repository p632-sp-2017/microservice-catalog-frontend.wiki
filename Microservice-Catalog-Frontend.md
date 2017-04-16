---  

# Introduction:

Microservice Catalog project provides a comprehensive list of all the microservices developed by the developers of UITS.

MicroService-Catalog-Frontend is an application that contains the frontend assets of the project Microservice Catalog. The frontend contains a Java Spring Boot application that holds the JavaScript code developed with React and all the configuration files required to deliver the information (typically a list of all the available microservies) on the client side browser.

This wiki page explains about the developer setup - stating all the necessary softwares required for creating the correct environment to develop the application - and about how to get started with them.   

---   


# Developer Setup:

* Install NodeJS: This application uses the “Boron” (v6) version of nodeJS. Mac users use **brew install node** to install latest version of node on their machines. NVM (Node Version Manager) can be used to maintain and switch between multiple versions of NodeJS.

* Install Yarn: Yarn is used to install and manage all the required packages of nodeJS. Mac users can use **brew install yarn** to install yarn on their machines.

* Install Atom: Atom is a very good IDE for developing Javascript code. It has many plugins for writing code conveniently. Other potential IDEs that can be used are Sublime text or IntelliJ IDEA.

* Install create-react-app: Yarn can be used to globally install create-react-app. It is used to build react applications and it sets up the required development environment. Use **yarn install –g create-react-app** to install it.

* Install Java: The ReactJS application developed has to be integrated with a Java application. This project requires Java 7 or higher to create a Spring Boot application.

* Install Spring Tool Suite: STS can be used to initialize a Java Spring Boot application with well separated modules for building and testing. It provides a nice GUI for including all necessary packages like Zuul, Devtools, SpringDataMongoDB, Lombok etc., while setting up the project. A good alternative for STS is to use Eclipse IDE and manually build a Spring Boot application from scratch.  
  
---  

# Getting Started:

1. The first step in developing this application is to create a new Javascript React project using create-react-app. To initialize a new project and run it, use

   * create-react-app microServiceReactApplication

   This creates modules for building, testing, and packaging frontend assets and creates the required development environment. The next step shows how to start or run this application. For this, navigate to the ‘app’ folder of the generated application.

   * cd src/main/app

   * yarn install

   Running yarn install command before running the project for the first time will download and install all the stated dependencies needed for a successful compilation and run.

   * yarn start

   This command will start the application and opens the web browser that depicts everything developed using frontend assets.    

2. The second step is to create a **Java Spring Boot application** using Eclipse IDE or Spring Tool Suite. The React application created previously is supposed to be integrated with the Java application as the project needs additional functionalities provided by Java. One of such functionalities the frontend application uses is _Zuul_ – a service built to enable security, dynamic routing, and monitoring.

   To do so, place the entire ‘app’ folder of microServiceReactApplication in the ‘src/main’ of Spring Boot Application.
   Go to microservice-catalog-frontend/src/main/resources/application.properties and configure the server port and specify zuul properties.
