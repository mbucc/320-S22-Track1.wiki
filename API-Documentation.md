# Introduction
## Setting Up Spring Boot
* Clone the S6E Repo
* [Install Maven 3.2+](https://maven.apache.org/install.html) and follow the instructions to update your path variables

## Running the Project
* Do `./mvnw spring-boot:run` from in the top level of the backend folder.

## Accessing the Documentation
* Go to [http://localhost:8080/docs](http://localhost:8080/swagger-ui/index.html#/) while the API is running
* Login with username "admin" and password "admin"
* You will see an interactive documentation that lets you run API requests and specify parameters intuitively
* The following shows all possible controllers that can be queried

![image](https://user-images.githubusercontent.com/71150301/165596868-24e87cdc-b7dc-4c3c-ad70-f578506c6d1d.png)

* By clicking on one of the controllers, you can then try it out
* The following shows how to use Swagger to run a GET request to log_app_context with the parameter global_instance_id=accounting_server_000001. **Note that querying the API via Swagger does not require token authentication. Running GET requests from anywhere else (i.e. a frontend) does require authentication.** Token authentication is described in **Querying the API**.

![image](https://user-images.githubusercontent.com/71150301/165595946-52d27f4b-a9d2-481f-af4a-2fdc01ecc2ec.png)

* Note that swagger gives you the "Request URL" of `http://localhost:8080/api/log_app_context?global_instance_id=accounting_server_000001`
* If you're on the frontend team, this is the exact URL you would provide an axios request to get the data. **However, you would also need to provide the authentication token when accessing data outside of Swagger.**
* The process for acquiring and supplying tokens is shown below

# Querying the API
## Logging In
* Run a POST request to `http://localhost:8080/user`
* In the body of the POST request, specify a user and a password field
* You will receive back a "token". Save this token and use it to access data.
* The following is an example of a successful login using the Postman API platform to run the query.

![image](https://user-images.githubusercontent.com/71150301/165592949-1650b97e-985f-4448-a261-91122efcb888.png)

* Postman is a website that will automatically generate Node.js code for a given query, hence why I am using that for the sample queries

## Accessing Data
* Data is accessed by running a GET request to `http://localhost:8080/api/field_name` where `field_name` where field name is one of the options above.
* In the headers of the GET request, include a header called "Authorization" which holds the token generated during login
* The following is an example of a successful GET request using the Postman API platform to run the query.

![image](https://user-images.githubusercontent.com/71150301/165594591-d0c121e3-551a-4c5f-9707-94398680fadf.png)

## Query Parameters
**User** {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;token: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;error: string\
}\
Example Response: \
<img width="571" alt="image" src="https://user-images.githubusercontent.com/98424776/165589302-64560bfa-e2d4-40c8-9847-655cd91cdbe7.png">


**LogDetail** {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;globalInstanceId: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;businessDomain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;businessSubdomain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;version: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;localInstanceId: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eaiTransactionId: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eaiDomain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;hostname: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;application: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eventContext: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;component: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sev_info: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sev_succ: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sev_warn: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sev_err: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;priority_low: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;priority_med: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;priority_high: boolean\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;creationTime: string ($date-time)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;reasoningScope: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;processId: integer\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;categoryName: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;activity: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;msg: string\
}\
Example Response: \
<img width="610" alt="image" src="https://user-images.githubusercontent.com/98424776/165590032-47163dba-1d66-4bf2-9a8a-0c280502ae4b.png">


**LogDetailUnique** (all unique values for column; can be used to populate dropdowns) {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_subdomain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eai_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;application: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;event_context: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;component: string\
}\
Example Response: \
<img width="416" alt="image" src="https://user-images.githubusercontent.com/76840746/167746375-6329a53d-ecb2-4539-a2c7-0686dd26fb2b.JPG">


**LogAppContext** {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;globalInstanceId: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;appContextName: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;appContextValue: string\
}\
Example Response: \
<img width="416" alt="image" src="https://user-images.githubusercontent.com/98424776/165590324-78d57e62-a232-4422-8abc-7b7adfbac654.png">


**BusinessProcessLog** {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;application: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;activity: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;publishing_business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eai_transaction_create_time: string($date-time)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key2_app_context_value: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;global_instance_id: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eai_transaction_id: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eai_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_process: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key1_app_context_name: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key1_app_context_value: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key2_app_context_name: string\
}\
Example Response: \
<img width="513" alt="image" src="https://user-images.githubusercontent.com/98424776/165590665-1f68d2a7-0ee2-419c-ab4f-ac8cff930703.png">


**BusinessProcessLogUnique** (all unique values for column; can be used to populate dropdowns) {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;publishing_business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;eai_domain: string\
}\
<img width="416" alt="image" src="https://user-images.githubusercontent.com/76840746/167746446-e87ae2bf-8278-49cd-8a65-d4157b5820de.JPG">


**BusinessProcess** {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;publishing_business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_process: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key1_app_context_name: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key2_app_context_name: string\
}\
Example Response: \
<img width="379" alt="image" src="https://user-images.githubusercontent.com/98424776/165590828-0d5d18c5-e908-48e6-8e9b-e59147ad5e24.png">
