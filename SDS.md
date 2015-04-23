# Software Design Specification

####Design Main Goals:
* **GAE Based Server** - # As we lack of knowledge in server building, we'll start with building GAE server 
* **Data Base** - The Db is a very important feature of our product, so we'll work on it after the server is up and running
* **Application** - Build a simple application to show a  pre-installed data
* **Facebook Connect** - We will learn to use Facebook connection and interface
* **Data Import and Export** - Build and data engine to import and export data from the server, while using a predetermined data format
* **Pull Data from Sites** - Implement data pulling from sites and saving it to the Db
* **Web Oriented Application** - Upgrade the application to pull data from the server using the web.
* **Verification Engine** - Build an engine to Verify users and needed data
* **Chat** - Caht rooms management, selected data saving on the server. we leave this feature to the end as it is a feature not needed for the base system to run

#### Capabilities  

|  -  | **Capabilities** | **Priority** | **Description** | **Risks** |
| --- | --- | ---| --- | --- |
| 1 | Show Events | High | This is the main feature of the app | None |
| 2 | Facebook Login | High | Login to system using Facebook account | Problem Using API's |
| 3 | Event Search | High | Ability to search for an event | <ul><li>Connection failure</li> <li>Server running Errors</li><ul> |
| 4 | Chat | Low | Ability to chat with others attendees | <ul><li>Sever Failure</li><li>based on the features above</li><ul> |

####Product Distribution:
* **Events Shown in Calendar and List** - This is a main feature of the app ,thus it will be implemented first
* **Facebook Connect** - To manage user
* **Event Search** - a Key feature in the product ,based on last featured
* **Chat With Attendees** - To maintain the chat and open chat rooms

####[Development Page] (https://github.com/denbedilov/ATTENDER/wiki/Development)

####Diagrams
######[[Class Diagram and CRC|https://github.com/denbedilov/ATTENDER/wiki/Class-Diagram-and-CRC-Cards]]

#####[[Deployment Diagram|https://github.com/denbedilov/ATTENDER/wiki/Deployment-Diagram]]

#####[[Database Diagram|https://github.com/denbedilov/ATTENDER/wiki/Database-Diagram]]

#####[[Sequence Diagram|https://github.com/denbedilov/ATTENDER/wiki/Sequence-Diagram]]


####Document
**For More Info:** [SDS DOC](https://docs.google.com/document/d/19obyqOEDdvCUxkuxdN7V9fozt9BpKwmcDeCMdvN_Yhk/edit?usp=sharing) 

[[Product Documentation|https://github.com/denbedilov/ATTENDER/wiki/Product-Documentation]]

[User Manual](https://github.com/denbedilov/ATTENDER/wiki/User-Manual)