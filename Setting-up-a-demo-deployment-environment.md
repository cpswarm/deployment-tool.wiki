This page is a guide to quickly setup dummy devices (as Docker containers) to demo the Deployment Tool. 

Pre-requisites:
* Deployment Manager - [setup here](https://github.com/cpswarm/deployment-tool/wiki/Setting-up-the-Deployment-Manager)
* Docker
* Docker Compose

Open Deployment Manager's UI, login and get three tokens:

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
