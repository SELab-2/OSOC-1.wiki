# Prerequisites

Before starting, please make sure you have the following installed on your device:

* [docker](https://docs.docker.com/get-docker/)
* [openJDK 17](https://jdk.java.net/17/)

# Setting up the docker container

_Note: It doesn't matter whether you do this in a windows command prompt or a linux terminal as long as the docker is running on port 5432 on your device.
This is helpfull if you are using WSL 1 so you don't have to upgrade to WSL 2 just so you can link docker to your wsl. If you are running this in command prompt, make sure you remove the sudo before running it._

First head into the _docker_ directory. Then we want to build a docker image based upon our Dockerfile. 

```shell
sudo docker build -t osoc_postgres_image_local_dev:latest .
```

After that, we want to run the docker image in a container with the default postgres properties and expose port 5432:

```shell
sudo docker run -d \
  --name osoc_postgres_container_local_dev \
  -p 5432:5432 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=osoc \
  osoc_postgres_image_local_dev:latest
```
Note: restarting your device will stop the docker image but will not delete the container. To start the container again, you have to run
```shell
sudo docker container start osoc_postgres_container_local_dev
```

# Setting up the backend

Navigate to the _backend_ directory. Then we want to compile and run the backend project.
```shell
./mvnw spring-boot:run
```

The backend should now be available on
```
http://localhost:8080/api/
```