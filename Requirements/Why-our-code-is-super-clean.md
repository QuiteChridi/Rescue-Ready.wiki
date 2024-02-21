# Clean Code Documentation
The SOLID principles have been used to ensure high code quality, modularity and reusability. 

## Dependency Inversion
**What**
The dependency inversion principle states, that high level architecture should not depend directly on low level architecture, instead both should depend on abstractions defined on a high level. 
**How**  
We ensured, that the controllers do not depend upon the models. Each Class inside the models package implements one or multiple abstractions defined at the controllers package
**Example**


## Interface segregation
**What**
The interface segregation principle states, that classes should not need to know about any methods they do not use i.e. abstractions should be split in a way, that they ensure high cohesion. 
**How**
The interfaces used by the classes inside the controllers package are seperated in such a way that each controller is able to use client specific interfaces and is not able to see any methods which it does not need. 
**Example**
The UserFactory located at the models package implements three different interfaces (AbstractUserFactory, AccountManager, FriendManager) which serve different Controllers and have different responsibilites. The AccountManager interface provides methods to create/delete users in the database as well as checking user credentials. This functionality is used by the Login Controller. On the other hand the FriendManager provides methods in regard of managing friendships and is used by the Friend Controller. The AbstractUserFactory is used to fetch users from the Database and therefore used by many controllers.  

## Low Coupeling/Single Responsibility 
The Classes inside the models package e.g. the Factories are not interconnected in any way, therefore reducing coupeling and enabeling change and/or modification of any class. The object produced by a factory is always an inner class of said factory.

The controllers are completely independet from each other and each controller strives to serve a specific task (e.g.Log In procedure,Profile Page...), for specific views, although some coupeling was deemed necessary in order to reduce duplication of code. For example the Inventory Controller is responsible of adding to and removing from an Users inventory (jokers and coins in our case) which is a functionality needed for buying jokers on the shop page as well as spending them on the quiz page.