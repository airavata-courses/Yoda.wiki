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

- To run python services, you first need to setup a virtual environment in each of the python service directory.
  [Please follow this link for getting the virtual environment setup](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#installing-virtualenv)

- Please be aware that the below commands are just for running the code in a Windows system. Commands for running in Linux/ macOS will be updated shortly. Thankyou for your patience.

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
 2. Run `python -m venv env` to setup the virtual environment to run the service.
 3. run 'env/bin/activate' command to enter the python virtual environment.
 4. run 'pip install -r requirements.txt' command to install required packages.
 5. Move to the Controllers directory.
 6. run 'python server.py' command to start the service.
```

## 4. Data Model Service

### Steps to run the service
```
 1. Within the project directory move to DataModel folder.
 2. Run `python -m venv env` to setup the virtual environment to run the service.
 3. run 'env/bin/activate' command to enter the python virtual environment.
 4. run 'pip install -r requirements.txt' command to install required packages.
 5. run 'python app.py' command to start the Kafka Producer Consumer endpoint for the model service.
```

## 5. Data Post Process Service

### Steps to run the service
```
 1. Within the project directory move to DataPostProcess folder.
 2. Run `python -m venv env` to setup the virtual environment to run the service.
 3. run 'env/bin/activate' command to enter the python virtual environment.
 4. run 'pip install -r requirements.txt' command to install required packages.
 5. run 'python app.py' command to start the Kafka Producer Consumer endpoint for the post process service.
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
 2. Run `python -m venv env` to setup the virtual environment to run the service.
 3. run 'env/bin/activate' command to enter the python virtual environment.
 4. run 'pip install -r requirements.txt' command to install required packages.
 5. Move to the Controllers directory.
 6. run 'python server.py' command to start the service.
```


## 7.User Interface

### Execute the service
```
 1. Within the project directory move to ui folder.
 2. run 'npm install' command to install required packages
 3. run 'npm start' command to start the service
```

***
## Walk through of the system after firing it up.
 
 > Please ensure that the gateway server and other microservices are running before accessing the client UI, to avoid unnecessary error in data fetch!
 
 1. Fire up your browser (preferably Chrome 👍 ) and hit localhost:3000/ to access the User Interface.
 2. As you see, we have a dashboard home which has features that are accessible to non registered participants. (Feel free to check that out without signup).
 2. You can create an account by clicking sign up link and providing the necessary details.
 3. You can login with your credentials.
 4. You can submit a Nexrad job by selecting a date and provided radar stations on the 'submit' button.
 5. After your task is submitted, you can view your results and past activities in **Activities** tab.
 

> Feel free to raise issues [here](https://github.com/airavata-courses/Yoda/issues/new) on future enhancements 👍, bugs 👎  and other observartions 💯  with appropriate labels and a brief description.

# Thanks for taking a walk through our system.

## Reach out to us with your feedback:
- [Goutham Gopal](mailto:ggopal@iu.edu)
- [Shruti Desai](mailto:desaish@iu.edu)
- [Tanvi Thote](mailto:tthote@iu.edu)
