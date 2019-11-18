This page is a guide to quickly setup the Deployment Tool with Docker containers. 

Pre-requisites:
* Docker
* Docker Compose

The Deployment Tool consists of server and client components. 

## Setting up the server
Download the following Docker Compose script:
```
wget https://raw.githubusercontent.com/cpswarm/deployment-tool/master/manager/docker-compose.yml
```
This script will run three containers:
* Elasticsearch: Database for the deployment manager
* Deployment Manager: the server component
* Deployment UI: a web-ui for deployment manager

```
docker-compose up -d
```