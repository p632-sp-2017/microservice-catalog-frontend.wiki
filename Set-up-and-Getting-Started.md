
This page describes the applications required to be installed on the developer’s system to configure and run the project.

Install the following softwares:  
* Java 8  
* Node  
* ReactJS  
* Redux 
* Yarn  

From terminal:  
Navigate to microservice-catalog-frontend  
```mvn clean package```  
 
Navigate to the target folder and run the following command:  
```java -jar <artifactID>-<version>.jar```
  
```java -jar mscatalog-1.0-SNAPSHOT.jar```

Open any browser and type  
```http:hostname:port/catalog```  

This will open the home page of our application that shows a list of all the microservices.