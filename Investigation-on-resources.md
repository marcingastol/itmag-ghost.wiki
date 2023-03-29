# Introduction

Before choosing specific Azure resources, it is essential to understand the requirements and constraints of the project to ensure the selected services meet the customer's needs.

Decided to make comparison of alternative Azure resources that could be considered for this project, along with the reasons why the some choices may still be preferable.

# Decision

## Azure App Service (Linux) with Docker vs. Azure Kubernetes Service (AKS)

* Azure Kubernetes Service (AKS) is a managed Kubernetes platform that can deploy and manage containerized applications.
* AKS is more powerful and flexible but comes with increased complexity and management overhead compared to Azure App Service.
* For this project, Azure App Service (Linux) with Docker was chosen because it provides a simpler and more cost-effective solution for deploying the Ghost Blog platform without the need for advanced container orchestration.

## Azure Database for MySQL vs. Azure Cosmos DB with the Azure Cosmos DB's API for MongoDB

* Azure Cosmos DB is a globally distributed, multi-model database service that supports multiple APIs, including the API for MongoDB which can be used to store data for the Ghost Blog platform.
* Cosmos DB provides higher scalability, lower latency, and global distribution capabilities but may result in higher costs compared to Azure Database for MySQL.
* Azure Database for MySQL was chosen for this project because it directly meets the Ghost Blog platform's requirements and it is a more cost-effective and straightforward solution.

## Azure Functions vs. Azure Logic Apps

* Azure Logic Apps is another serverless offering that can be used to create and run workflows that integrate with various services
* Logic Apps offer a visual designer and a wide range of connectors but they are less flexible than Azure Functions when it comes to custom code execution and performance.
* Azure Functions were chosen for this project because they provide more flexibility for custom code execution and better performance for the required serverless function.

## Azure Log Analytics vs. Azure Application Insights

* Azure Application Insights is an application performance management service that provides monitoring and diagnostics for applications running in Azure or on-premises.
* Application Insights focuses on monitoring application performance and user experience, while Log Analytics is more focused on collecting and analyzing logs and metrics from various Azure resources.
* Azure Log Analytics was chosen for this project because it offers a broader scope of monitoring capabilities for the entire environment, including App Service, Azure Database for MySQL and Azure Functions.

