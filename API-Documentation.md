User {\
&nbsp;&nbsp;&nbsp;user: string\
   token: string\
   error: string\
}\
Example Response: \
<img width="571" alt="image" src="https://user-images.githubusercontent.com/98424776/165589302-64560bfa-e2d4-40c8-9847-655cd91cdbe7.png">


Log Detail {\
   globalInstanceId: string
   businessDomain: string
   businessSubdomain: string
   version: string
   localInstanceId: string
   eaiTransactionId: string
   eaiDomain: string
   hostname: string
   application: string
   eventContext: string
   component: string
   severity: integer
   priority: integer
   creationTime: string ($date-time)
   reasoningScope: string
   processId: integer
   categoryName: string
   activity: string
   msg: string
}
Example Response: 
<img width="610" alt="image" src="https://user-images.githubusercontent.com/98424776/165590032-47163dba-1d66-4bf2-9a8a-0c280502ae4b.png">


LogAppContext {
   globalInstanceId: string
   appContextName: string
   appContextValue: string
}
Example Response: 
<img width="416" alt="image" src="https://user-images.githubusercontent.com/98424776/165590324-78d57e62-a232-4422-8abc-7b7adfbac654.png">


BusinessProcessLog {
   application: string
   activity: string
   publishing_business_domain: string
   eai_transaction_create_time: string($date-time)
   key2_app_context_value: string
   global_instance_id: string
   business_domain: string
   eai_transaction_id: string
   eai_domain: string
   business_process: string
   key1_app_context_name: string
   key1_app_context_value: string
   key2_app_context_name: string
}
Example Response: 
<img width="513" alt="image" src="https://user-images.githubusercontent.com/98424776/165590665-1f68d2a7-0ee2-419c-ab4f-ac8cff930703.png">


Business Process {
   publishing_business_domain: string
   business_process: string
   key1_app_context_name: string
   key2_app_context_name: string
}
Example Response: 
<img width="379" alt="image" src="https://user-images.githubusercontent.com/98424776/165590828-0d5d18c5-e908-48e6-8e9b-e59147ad5e24.png">
