# Introduction

Before choosing specific Azure resources, it is essential to understand the requirements and constraints of the project to ensure the selected services meet the customer's needs.

Decided to make comparison of alternative Azure resources that could be considered for this project, along with the reasons why the some choices may still be preferable.

# Overview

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

# Decision

The chosen Azure resources align with the customer's requirements and provide a scalable, secure and highly available solution that is cost-optimized and easy to maintain and develop in the future.

## Azure App Service (Linux) with Docker

The Ghost Blog platform is available as a Docker image (ghost:alpine) on Docker Hub, making it convenient to use a service that supports Docker containers.
Azure App Service (Linux) allows for easy deployment and management of Docker containers and provides built-in features like custom domains, SSL, and autoscaling.
App Service (Linux) also supports multiple deployment slots, which simplifies the process of releasing new versions of the application without downtime.

## Azure Database for MySQL

Ghost Blog platform requires a MySQL database for its backend.
Azure Database for MySQL is a fully managed, scalable, and secure service that simplifies database management and maintenance.
The service offers geo-redundancy and built-in monitoring, which aligns with the customer's requirements for high availability and observability.

## Azure Functions

The customer requires a serverless solution to delete all posts at once.
Azure Functions provide a scalable and cost-effective serverless option that can be easily integrated with the Ghost Blog platform.
Azure Functions also support monitoring and alerting through Log Analytics, addressing the customer's observability needs.

## Azure Log Analytics

The customer needs tools to support their operations and help them visualize and debug the state of the environment.
Azure Log Analytics collects and analyzes logs and metrics from various Azure resources, such as App Service, Azure Database for MySQL, and Azure Functions.
The service helps improve troubleshooting capabilities and optimize performance, meeting the customer's requirements for observability.