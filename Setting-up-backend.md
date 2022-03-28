# Environment variables

Add the following to the end of your ~/.bashrc file. Fill out the variables with the ones that you would like to use.
```shell
export OSOC_DB_USERNAME=<your-db-username>
export OSOC_DB_PASSWORD=<your-db-password>
export OSOC_DB_DBNAME=<your-db-name>
export OSOC_DB_URL="jdbc:postgresql://localhost:5432/$OSOC_DB_DBNAME"
```

Note: After adding the variables to the ~/.bashrc file, you should either restart your terminal or run the following
```shell
source ~/.bashrc
```

# Setting up postgres

To run the database used for the backend, you can use either a docker container or just run postgres locally.

If you want to run the postgres database locally, please go directly to the [postgres](#setting-up-the-postgres-database) setup.

## Setting up the docker container

Before starting, please make sure [docker](https://docs.docker.com/get-docker/) is installed on your device.

_Note: It doesn't matter whether you do this in a windows command prompt or a linux terminal as long as the docker is running on port 5432 on your device.
This is helpful if you are using WSL 1 so you don't have to upgrade to WSL 2 just so you can link docker to your WSL. If you are running this in command prompt, make sure you remove the sudo before running it._

First head into the _docker_ directory. Then we want to build a docker image based upon our Dockerfile. 

```shell
sudo docker build -t osoc_postgres_image:latest .
```

After that, we want to run the docker image in a container with the login properties and expose port 5432. 
We want to create a volume that connects `/var/lib/postgresql/data:/var/lib/postgresql/data` so that the data doesn't get lost when the docker gets deleted.

```shell
sudo docker run -d \
  --name osoc_postgres_container \
  -p 5432:5432 \
  -v /var/lib/postgresql/data:/var/lib/postgresql/data \
  -e POSTGRES_USER=$OSOC_DB_USERNAME \
  -e POSTGRES_PASSWORD=$OSOC_DB_PASSWORD \
  -e POSTGRES_DB=$OSOC_DB_DBNAME \
  osoc_postgres_image:latest
```
Note: restarting your device will stop the docker image but will not delete the container. To start the container again, you have to run
```shell
sudo docker container start osoc_postgres_container
```

## Setting up the postgres database

Please make sure [postgres](https://www.postgresql.org/download/) is installed on your device.

We want to create a database with the correct login properties in the postgres application.
```shell
sudo -u postgres psql -c "CREATE DATABASE $OSOC_DB_DBNAME;"
sudo -u postgres psql -c "CREATE USER $OSOC_DB_USERNAME WITH ENCRYPTED PASSWORD $OSOC_DB_PASSWORD;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE $OSOC_DB_DBNAME TO $OSOC_DB_USERNAME;"
```

# Setting up the backend

Please make sure [openJDK 17](https://jdk.java.net/17/) is installed on your device.

## Development
Navigate to the _backend_ directory. Then we want to compile and run the backend project.
```shell
./mvnw spring-boot:run
```

## Production

Please make sure [Maven 3.8.4](https://archive.apache.org/dist/maven/maven-3/3.8.4/binaries/) is installed on your device.

Navigate to the _backend_ directory. Then we want to build the backend project using Maven.
```shell
mvn -B package --file pom.xml
```
After that, run the jar file
```shell
sudo -E java -jar {repo_dir}/backend/target/backend-0.0.1-SNAPSHOT.jar &
```

The backend should now be available on
```
http://localhost:8080/api/
```

# Setting up the first admin

Please make sure a user had been created using the register page or using the POST method onto https://localhost:8080/api/users.
This is to create the first admin in the database since there is no other admin that can grant a user the admin role.

Note: Editing the database this way should only be done to create the first admin. 
If you want to edit anything else, please use the frontend or use the different endpoints.

## Development
It is also possible to follow the [production](#production) instructions for this, as the terminal is used for that.

For development, you can also use the intellij interface.
On the very far right of intellij, you can clik on the database tab.
Next, you need to click on the '+' and then select Data Source > PostgreSQL. You need to fill out the correct information.
If you haven't setup environment variables, postgres should be running on the default values.
The username default is postgres, the password default is postgres and the database name default is osoc.
After this is correctly entered, select apply and ok.
In the database tab, there should now be a PostgreSQL tab. 
If you don't see anthing when you try and open it, you need to right click it and then click refresh.
Next, go to databases > osoc > schemas > public
Then, double click on the account table.
Change the role of the correct row to 0 and the submit using ctrl+enter or using the button on the taskbar.

## Production
### Without docker
If you are just using postgresql, then you should run the following and only follow the [last few steps](#postgresql-statements).
```shell 
psql -U $OSOC_DB_USERNAME $OSOC_DB_DBNAME -W
```

### With docker
The container name can be found using
```shell
sudo docker ps
```

Then we want to go into the psql cli.
**If you have setup environment variables, then you should only enter the container name. 
Otherwise you need to enter the default values. This should only be done in development since we highly recommend using environment variables in production.**
The username default is postgres, the password default is postgres and the database name default is osoc.
```shell
sudo docker exec -it <container-name> psql -U $OSOC_DB_USERNAME $OSOC_DB_DBNAME -W
```
### PostgreSQL statements
After that, we want to list all the users to get their ids and assign the admin role to the correct user using the corresponding id.
```shell
SELECT * FROM account;
UPDATE account SET role=0 WHERE id='<id>';
```