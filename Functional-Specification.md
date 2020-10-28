# Introduction
The purpose of this document is to define the characteristics of the new modern time tracking system.

***

# Audience
This document targets the following audience:
* Architecture for consistency checks of the implementation concept;
* Individuals responsible for the product/systems;
* QA;

***

## Project Overview
The goal of the project is to provide easy and convenient way to track time spending. System allows to create tasks, set priorities, separate tasks by categories and see how much time was spent on different activities. Also it provides some notification facilities to keep user in the loop of planned activities.

***

## Functional requirements

### User Functional requirements
№ | Description
--- | ---
1| Sign up in system
2| Sign ip in system
3| Log out from the system
4| Create task in system
5| Change task status in system
6| Edit task in system
7| Archive task in system
8| View all the details about his tasks(start date, when status were changed, category, priority, description)
9| Delete task
10| View account statistic about completed/active tasks
11| View archived tasks
12| Subscribe on email notifications about system events (task activity based)
13| Unsubscribe from email notifications about system events (task activity based)

### Admin Functional requirements
№ | Description
--- | ---
1| Sign up in system
2| Sign ip in system
3| Log out from the system
4| Make user temporary unavailable to login
5| Restore user availability to login
6| View all the details about users accounts

***

## Non functional requirements
### Performance
* The application shall load and be usable within 3 seconds.
* The system shall be able to support 500 simultaneous users.
### Reliability
* The system shall work even if errors are occured.
* The system shall be available 80% time per month.
### Usability
* The user shall see all his or other users' changes dynamically.
* The interface should be easy to use without a tutorial.
### Supportability
* The system shall be available and usable in all available modern browsers.
### Maintainability
* The system shall be easy for testing.

***

## Architecture Overview
Mainly project architecture is based on monolith strcture. We use 3 tier architecture approach along with MVC and Repository design patterns. Also one module (email notification) is implemented as a standalone gRPC service.

The base of the whole system is a Model-View-Controller (MVC) architectural pattern, which separates an application into three main groups of components: Models, Views, and Controllers. It helps to achieve separation of concerns.

Email notification module is implemented as separate gRPC service. It help us to focuse on high performance as it uses the HTTP/2 protocol to transport binary messages and relies on the Protocol Buffers language to define service contracts.

As a database we use MSSQL. For managing and creating db models we relies on entity framework and Code First approach.

Our application will be hosted on Kestrel servers (gRPC email service will be hosted as a separate application).


<img width="1600" alt="db" src="https://user-images.githubusercontent.com/24880621/97484944-17b29100-1962-11eb-8136-02e4cd628e9c.png">

***

## Use Case Model
### List of actors
* Admin
* User
* Guest
## Use Case Diagrams
### Guest role
<img width="500" alt="db" src="https://user-images.githubusercontent.com/22458147/97345600-eae37880-1892-11eb-9589-669fbbffa914.png">

***

### User role

<img width="1600" heigth="2000" alt="db" src="https://user-images.githubusercontent.com/22458147/97345695-0e0e2800-1893-11eb-9cdd-dc6aa9cfdd18.png">

***

### Admin role

<img width="1000" heigth="2000" alt="db" src="https://user-images.githubusercontent.com/22458147/97345701-10708200-1893-11eb-8ad9-c8f8323a11e1.png">

***

## System Sequence Diagrams
<img width="1000" heigth="2000" alt="db" src="https://user-images.githubusercontent.com/22458147/97345705-12d2dc00-1893-11eb-9f8f-f0219bc0ae16.png">

***

## Database Diagrams
<img width="1000" alt="db" src="https://user-images.githubusercontent.com/22458147/97345863-4d3c7900-1893-11eb-9777-91c8510f1ed9.png">

***
