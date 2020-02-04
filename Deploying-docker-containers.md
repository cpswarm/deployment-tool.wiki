The best way to run docker container using the Deployment Tool is as follows:

### Install
Make sure the container name is not taken, then create the container with appropriate configuration such as a name. Example:

```
docker rm -f container_name; docker create --name container_name image_name
```

### Run
Start the container in attached mode (foreground)
```
docker start -a container_name
```
