This page is a guide to quickly setup the Deployment Tool with Docker containers. 

Pre-requisites:
* Docker
* Docker Compose

The Deployment Tool consists of server and client components. 

## Setting up the server
Download the following Docker Compose script:
```bash
wget https://raw.githubusercontent.com/cpswarm/deployment-tool/master/manager/docker-compose.yml
```
This script will run three containers:
* Elasticsearch: Database for the deployment manager
* Deployment Manager: the server component
* Deployment UI: a web-ui for deployment manager

Before running the script, execute the following command to create a key pair for the deployment manager:
```bash
docker run --rm -v $(pwd)/volumes/keys:/home/keys linksmart/deployment-manager -newkeypair keys/manager
```
This above command creates and stores the key pair in `./volumes/keys`. This path should be the same as the one set in the Docker Compose script, so any changes should be reflected in there as well.

Run the Docker Compose script. Execute this from the same directory as you executed the previous command. 
```bash
docker-compose up -d
```
Check and make sure that all the containers are running (`docker-compose ps').

You should now be able to access the server at [http://localhost:8080](http://localhost:8080) and the UI at [http://localhost:8090](http://localhost:8090).

## Setup dummy devices
First, open the UI, login and get 3 tokens:

img
img

Download the Docker Compose script:
```bash
wget https://raw.githubusercontent.com/cpswarm/deployment-tool/master/agent/docker-compose.yml
```
