# Introduction

Based on the customer's requirements and your preferred Azure resources, the following Architecture Design can be proposed for the Ghost Blog platform

# High-level architecture diagram

![Diagram bez tytułu drawio](https://user-images.githubusercontent.com/62604769/228663391-55550bd2-f924-4f13-b7d7-2bd3189053e0.png)


# Detailed explanation

Detailed explanation of the chosen Azure resources and their roles in the solution:

**Azure App Service (Linux) with Docker**: Hosts the Ghost Blog platform using the ghost:alpine Docker image. It provides a scalable and easy-to-manage environment for the web application.

**Azure Database for MySQL**: Stores the data for the Ghost Blog platform. This managed database service offers built-in high availability and scalability to handle varying loads.

**Azure Front Door**: Provides global load balancing and acceleration for the web application. It helps to distribute incoming traffic across multiple instances of the App Service and improve the overall performance for end-users.

**Azure CDN**: Serves static assets like images, stylesheets, and scripts, reducing the load on the App Service and improving performance for end-users by caching content at edge locations closer to them.

**Azure Functions**: Implements the serverless function to delete all posts at once. This feature allows the customer to perform bulk operations without putting extra load on the App Service.

**Azure Log Analytics**: Collects and analyzes logs and metrics from various Azure resources, including App Service, Database for MySQL, and Azure Functions. It provides observability and helps the customer's DevOps teams monitor and troubleshoot the environment.

**Azure Storage**: Stores the media files and other assets used by the Ghost Blog platform. This scalable storage service ensures that the App Service does not get overwhelmed with static content.

# Appendix

Rationale behind the selection of specific Azure resources:

* The chosen resources offer a cost-effective, scalable, and easy-to-manage solution that meets the customer's requirements.
* Azure App Service (Linux) with Docker simplifies the deployment and management of the Ghost Blog platform while offering autoscaling capabilities to handle traffic spikes.
* Azure Database for MySQL provides a managed database service specifically designed for the Ghost Blog platform's data storage needs.
* Azure Front Door and Azure CDN help to improve the performance of the web application by distributing traffic and caching content closer to the end-users.
* Azure Functions enables the implementation of serverless features without adding complexity to the App Service.
* Azure Log Analytics provides a centralized solution for monitoring and observability across the various Azure resources in the environment.