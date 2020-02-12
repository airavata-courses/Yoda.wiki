This page gives detailed information about how to clone and contribute to our project!

# Getting Started

This document is a step-by-step guide to get the system up and running on your local machines.

### Clone the project from Release_1 branch
```
git clone -b Release_1 https://github.com/airavata-courses/Yoda.git
```

### Software Necessary to locally host the system.

1. [NodeJS](https://nodejs.org/en/download/)
2. [Docker](https://www.docker.com/products/docker-desktop)
3. [Python](https://www.python.org/downloads/)
4. [Java](https://java.com/en/download/manual.jsp)
5. [Spring Boot](https://spring.io/tools3/sts/all)

> Get all the above installation complete without error before moving on with the rest of the documentation!

> You don't have to worry about Database setup as it is handled by Mongo Client on cloud. All the necessary connections are already pre-built into the microservices.
 
# Running Zookeeper and Kafka
```
- Open the project folder and move to the Docker-files folder.
- Run the command: `docker-compose up`
- Zookeeper and Kafka will start running locally on port 9092.
```

# Now get started with the system setup for running each microservice and connecting it to the UI.

- Open your preferred IDE and open the cloned project folder, oh and keep in mind you might need a lot of terminals to run each microservice concurrently!

## 1. Gateway Service

### Steps to run the service

```
1. Within the project directory move to the GatewayServer folder.
2. run 'npm install' command to install the required packages.
3. run 'nodemon server.js' command to start the Gateway for the project.
```
## 2. User Service

### Steps to run the service
```
 1. Within the project directory move to User folder.
 2. run 'npm install' command to install required packages.
 3. run 'npm run dev' command to start the service.
```

## 3. Data Retrieval Service

### Steps to run the service
```
 1. Within the project directory move to DataRetrieval folder.
 2. run 'env/bin/activate' command to enter the python virtual environment.
 3. run 'pip install -r requirements.txt' command to install required packages.
 4. Move to the Controllers directory.
 5. run 'python server.py' command to start the service.
```

## 4. Data Model Service

### Steps to run the service
```
 1. Within the project directory move to DataModel folder.
 2. run 'env/bin/activate' command to enter the python virtual environment.
 3. run 'pip install -r requirements.txt' command to install required packages.
 4. run 'python app.py' command to start the Kafka Producer Consumer endpoint for the model service.
```

## 5. Data Post Process Service

### Steps to run the service
```
 1. Within the project directory move to DataPostProcess folder.
 2. run 'env/bin/activate' command to enter the python virtual environment.
 3. run 'pip install -r requirements.txt' command to install required packages.
 4. run 'python app.py' command to start the Kafka Producer Consumer endpoint for the post process service.
```

## 6. Session Management Service

> Assuming you have Spring Boot application installed in your system.


### Steps to run the service
```
 1. Import folder "Yoda/Session/KafkaConsumer" in Spring Boot.
 2. Run the project as "Spring Boot App".
```

## 7. Real Time Service

### Steps to run the service
```
 1. Within the project directory move to RealTime folder.
 2. run 'env/bin/activate' command to enter the python virtual environment.
 3. run 'pip install -r requirements.txt' command to install required packages.
 4. Move to the Controllers directory.
 5. run 'python server.py' command to start the service.
```


## 7.User Interface

### Execute the service
```
 1. Within the project directory move to ui folder.
 2. run 'npm install' command to install required packages
 3. run 'npm start' command to start the service
```

***
## Accessing the system after the setup is done
 * Now you can go to localhost:3000/ to access the services from the User Interface
 * You can create an account by clicking sign up link and providing the necessary details
 * You can login with your credentials
 * You can submit a task by selecting a date and provided radar stations on the 'submit task' tab
 * After your task is submitted, you can view your results and pasts sessions on 'sessions' tab
 * Feel free to create issues [here](https://github.com/airavata-courses/Yoda/issues/new) related to errors and fixes with appropriate labels and brief description
