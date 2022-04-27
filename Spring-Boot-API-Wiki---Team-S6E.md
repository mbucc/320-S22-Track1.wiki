# Introduction
## Setting Up Spring Boot
* Clone the S6E Repo
* [Install Maven 3.2+](https://maven.apache.org/install.html) and follow the instructions to update your path variables

## Running the Project
* Do `./mvnw spring-boot:run` from in the top level of the backend folder.

## Accessing the Documentation
* Go to [http://localhost:8080/swagger-ui/index.html#/](http://localhost:8080/swagger-ui/index.html#/) while the API is running
* Login with username "admin" and password "admin"

# Querying the API
## Logging In
* Run a POST request to `http://localhost:8080/user`
* In the body of the POST request, specify a user and a password field
* You will receive back a "token". Save this token and use it to access data.
* The following is an example of a successful login using the Postman API platform to run the query.

![image](https://user-images.githubusercontent.com/71150301/165592949-1650b97e-985f-4448-a261-91122efcb888.png)

