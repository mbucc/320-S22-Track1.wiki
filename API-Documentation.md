User {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;token: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;error: string\
}\
Example Response: \
<img width="571" alt="image" src="https://user-images.githubusercontent.com/98424776/165589302-64560bfa-e2d4-40c8-9847-655cd91cdbe7.png">


Log Detail {\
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;severity: integer\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;priority: integer\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;creationTime: string ($date-time)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;reasoningScope: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;processId: integer\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;categoryName: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;activity: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;msg: string\
}\
Example Response: \
<img width="610" alt="image" src="https://user-images.githubusercontent.com/98424776/165590032-47163dba-1d66-4bf2-9a8a-0c280502ae4b.png">


LogAppContext {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;globalInstanceId: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;appContextName: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;appContextValue: string\
}\
Example Response: \
<img width="416" alt="image" src="https://user-images.githubusercontent.com/98424776/165590324-78d57e62-a232-4422-8abc-7b7adfbac654.png">


BusinessProcessLog {\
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


Business Process {\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;publishing_business_domain: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;business_process: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key1_app_context_name: string\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key2_app_context_name: string\
}\
Example Response: \
<img width="379" alt="image" src="https://user-images.githubusercontent.com/98424776/165590828-0d5d18c5-e908-48e6-8e9b-e59147ad5e24.png">
