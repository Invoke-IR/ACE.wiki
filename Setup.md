ACE is mainly comprised of three parts: a messaging system for handling result data, a database for storing ACE information, and a web interface to manage and task the platform. These three parts have been made available as Docker Containers in the [ACE-Docker](https://github.com/Invoke-IR/ACE/tree/master/ACE-Docker) repository. For specific instructions on provisioning the ACE containers please see below.

## Generic Setup
### Requirements
* Ubuntu 14.04 (Server or Desktop)
  * 4 GB RAM
* Windows 10

### First Steps
* Identify the IP Address of both systems (Ubuntu and Windows 10)

## Docker
ACE is composed of 3 services, RabbitMQ, MSSQL, and Nginx. ACE comes with a Docker image for each of these services. For more information about each Docker image please visit the individual image's page on Docker Hub:
* [RabbitMQ](https://hub.docker.com/r/specterops/ace-rabbitmq/)
* [SQL Server](https://hub.docker.com/r/specterops/ace-sql)
* [Nginx](https://hub.docker.com/r/specterops/ace-nginx/)

To streamline 
## Web Service

