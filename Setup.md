ACE is mainly comprised of three parts: a messaging system, a database, and a web interface. These three parts have been made available as Docker Containers in the [ACE-Docker](https://github.com/Invoke-IR/ACE/tree/master/ACE-Docker) repository. For specific instructions on provisioning the ACE containers please see below.

## RabbitMQ
RabbitMQ is a messaging system that serves as the enrichment and output backend for ACE. When scans are run, results are sent to the Web Service and which forwards each result to RabbitMQ for enrichment (Virus Total Hash Lookups) and/or Output (Flat Log File or a SIEM).

Luckily, RabbitMQ provides a preconfigured [docker container](https://hub.docker.com/_/rabbitmq/) that can be built with minimal configuration.

To start the RabbitMQ docker container, run the command shown below (NOTE: a custom username and password can be specified):
```
docker run -d --hostname ace-rabbitmq --name ace-rabbit -e RABBITMQ_DEFAULT_USER=[username] -e RABBITMQ_DEFAULT_PASS=[password] -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

## [SQL Server](https://github.com/Invoke-IR/ACE/blob/master/ACE-Docker/New-AceDatabase.ps1)
ACE relies on a backend MS SQL Server to store application data. 

<blockquote class="imgur-embed-pub" lang="en" data-id="C58Iwi4"><a href="//imgur.com/C58Iwi4">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

## [Web Server](https://github.com/Invoke-IR/ACE/blob/master/ACE-Docker/New-AceWebsite.ps1)
Once the RabbitMQ and SQL Server containers are provisioned, you are ready to build the ACE-WebService container. 