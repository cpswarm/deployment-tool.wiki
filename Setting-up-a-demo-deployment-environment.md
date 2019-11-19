This page is a guide to quickly setup the Deployment Tool with Docker containers. 

Pre-requisites:
* Docker
* Docker Compose
* Available ports: 8080, 8090, 5556, 5557 (can be changed)

The Deployment Tool consists of server and client components. 

## Setting up the server
In a directory called `manager`, download the following Docker Compose script:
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
Check and make sure that all the containers are running (`docker-compose ps`).

Tip: Elasticsearch may fail to start for lack of permissions. In that case, change the volume ownership:
```bash
sudo chown -R 1000:1000 volumes/elasticsearch
```

You should now be able to access the server at [http://localhost:8080](http://localhost:8080) and the UI at [http://localhost:8090](http://localhost:8090).

## Setting up dummy devices
First, open the UI, login and get three tokens:

![Sign In](https://raw.githubusercontent.com/wiki/cpswarm/deployment-tool/figures/tutorial-signin.jpg)
![Get tokens](https://raw.githubusercontent.com/wiki/cpswarm/deployment-tool/figures/tutorial-tokens.jpg)

In a directory called `agents`, download the Docker Compose script for dummy devices:
```bash
wget https://raw.githubusercontent.com/cpswarm/deployment-tool/master/agent/docker-compose.yml
```
Modify docker-compose.yml and set the value of `AUTH_TOKEN` for each container to one of the three tokens that you retrieved using the UI.

Run the Docker Compose script:
```bash
docker-compose up -d
```
Check and make sure that all the containers are running (`docker-compose ps`).

You should now be able to see the discovered devices on the UI:
![Discovered devices](https://raw.githubusercontent.com/wiki/cpswarm/deployment-tool/figures/tutorial-discovered.jpg)
