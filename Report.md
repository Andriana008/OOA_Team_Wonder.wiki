# CI/CD pipelines

We have separate branch where azure CI/CD is configured - [feature-deploy](https://github.com/Andriana008/OOA_Team_Wonder/tree/feature-deploy)

![cicd](https://user-images.githubusercontent.com/24880621/102888363-47ad7a80-4461-11eb-80fd-77b5f5f5ad55.png)


CI/CD is configured for next resources (main MVC part, gRPC email service, SQL server):

![image](https://user-images.githubusercontent.com/24880621/102889322-20f04380-4463-11eb-9919-90ec081409cd.png)

After new commit is pushed to feature-deploy branch next actions will be triggered:
* Continuous integration triggers application build and unit tests;
* Continuous deployment trigger deployment of application artifacts with environment-specific parameters;
* Deployment to Web Apps;
* Azure Application Insights collects and analyzes health, performance, and data usage;

After that we are able to view all statistics from our deployed components.

### OOA-MVC CI/CD logs:

![ooa-mvc-cicd](https://user-images.githubusercontent.com/24880621/102888878-4cbef980-4462-11eb-89ac-e23b22626369.png)

### OOA-EmailService CI/CD logs:

![ooa-emailservice-cicd](https://user-images.githubusercontent.com/24880621/102888986-76782080-4462-11eb-8fab-bbb2f5ee995a.png)


***

# Storage
Azure SQL Database. Database models are created using Code First approach.

![image](https://user-images.githubusercontent.com/22458147/102780732-1bc9c080-439f-11eb-8dba-72f9b4948c33.png)

***

# Resiliency Model
In our application resiliency patterns are mainly used when we handle interaction between main app component (MVC application with database and all internal logic) and gRPC email service (service which sends emails when it receives request google protobuf request via HTTP/2 protocol):

* Retry - if email service didn't send any response, we going to send gRPC request one more time;
* Timeout - retry mechanism will be invoked after some predefined timeout;

Also we use Circuit Breaker pattern in login procedure - user account will be blocked if authentication failure counter exceeds some predefined value.

![state](https://user-images.githubusercontent.com/24880621/102819580-5dc52780-43dc-11eb-94e4-bcd47e09bfdd.png)

***


# Security Model

Application security is base on ASP.NET Core Identity:
* Is an API that supports user interface (UI) login functionality;
* Manages users, roles, passwords, profile data, roles, claims, tokens, email confirmation;

![secuiry](https://user-images.githubusercontent.com/24880621/102823160-08d8df80-43e3-11eb-8ef9-61dec636a9af.png)

Also communication between main component and gRPC email service is also done in a secure way as gRPC-based APIs need to defense against vulnerabilities, so the next security checks are handled:
* Content validation: Weed out malicious payload within the binary messages
* Application of rate limits: Rate limit a malicious client
* Authentication: Enforce authentication and authorization prior to granting access to data

## Interaction with a client

App Service is secured with HTTPS, so that client browsers can make secured HTTPS connections to our domain. It is possible to enforce HTTPS for out service - unsecured requests will be turned away before they even reach your application code.

Also there are a lot of other security configurations which could be applied (authenticate through Azure Active Directory (AD)
, restrict incoming source IP addresses, etc...). 

***


# Hosted Service
All components are hosted using [Azure](https://azure.microsoft.com/en-gb/free/search/?&ef_id=CjwKCAiArIH_BRB2EiwALfbH1A9XMsl6ypDfIPGxwot81VxjY8Krfn3smU-rdN61b8GFuDvTQOgz2BoCpZMQAvD_BwE:G:s&OCID=AID2100128_SEM_CjwKCAiArIH_BRB2EiwALfbH1A9XMsl6ypDfIPGxwot81VxjY8Krfn3smU-rdN61b8GFuDvTQOgz2BoCpZMQAvD_BwE:G:s)

Database Server and App insights for components also located in Azure.

![image](https://user-images.githubusercontent.com/22458147/102779182-76155200-439c-11eb-96c0-d8a8da9ed01a.png)

Here is a link for visiting our site: [TaskManager](https://ooa-mvc.azurewebsites.net/)

***


# Monitoring and Telemetry
Using tools provided by Azure Cloud, we collect a different kind of information about our product.

The image below shows general information about failed requests, server response time, and server requests.

![image](https://user-images.githubusercontent.com/22458147/102781118-c9d56a80-439f-11eb-9f8b-55630416ba06.png)

The image below shows detailed information about requests.

![image](https://user-images.githubusercontent.com/22458147/102781176-deb1fe00-439f-11eb-93e3-14f64b6a3b57.png)

The image below shows detailed information about exceptions.

![image](https://user-images.githubusercontent.com/22458147/102781216-f4bfbe80-439f-11eb-9cfc-7a678013363b.png)

The image below shows detailed information about failures.

![image](https://user-images.githubusercontent.com/22458147/102781274-16b94100-43a0-11eb-9b95-cb39af6b31ac.png)

The image below shows detailed information about performance.

![image](https://user-images.githubusercontent.com/22458147/102781323-2afd3e00-43a0-11eb-8853-e4d4579e0735.png)

The image below shows live metrics collecting during using the system.

![6](https://user-images.githubusercontent.com/22458147/102779892-aad5d900-439d-11eb-803f-2b393a25df49.jpg)

![image](https://user-images.githubusercontent.com/22458147/102781512-76afe780-43a0-11eb-88b3-86c8ce72f972.png)

***


