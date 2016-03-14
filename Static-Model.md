Static model is shown as a set of class diagrams for two main app's packages: core and bl (business logic).
## Core Domain 

App domain consists of multiple classes representing base app entities. The only unique entity here is a Message entity which is produced by the system only. 

![](https://github.com/JohnKhandygo/employee-managment/blob/master/diagrams/classes/domain.png)

## Core Package Structure

All classes except those ones that extends Entity interface are define main actors of the app. 
  * Repository --- interface for supporting repository design pattern.
  * MessageSender --- interface for supporting generic message sending to specific users.
  * apis --- set of interfaces defining available actions (use cases).

![](https://github.com/JohnKhandygo/employee-managment/blob/master/diagrams/classes/core.png)

## BL Package Structure

Business logic package contains only implementations of apis interfaces. The below diagram shows dependencies. The main goal here is to show that no dependencies points in the direction from core to bl.

![](https://github.com/JohnKhandygo/employee-managment/blob/master/diagrams/classes/bl.png)