## Simple Diagram

![image](https://github.com/usil/eventhos/assets/3322836/2fafd3ab-5ad0-4cd8-a413-78caa15069a2)



@startuml
left to right direction

```
rectangle source1 as "HR Sytem"
rectangle source2 as "CRM Sytem"
rectangle source3 as "ecommerce\nSytem"
rectangle eventhos
artifact target_1 as "account-api"
artifact target_2 as "notification\nservice"
artifact target_3 as "delivery\nsystem"

source1   --> eventhos : new employee
source2   --> eventhos : new customer
source3   --> eventhos : new order
eventhos  --> target_1
eventhos  --> target_2
eventhos  --> target_3
@enduml
```

## video demo


https://github.com/usil/eventhos/assets/3322836/ae8cc37a-b2d5-4a65-ad1f-d853271ed2aa

