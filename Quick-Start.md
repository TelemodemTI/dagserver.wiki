## Requirements

For the quick demo a docker image will be used to build and run the application, therefore, you must have a docker installation available

## Get Started

The most direct way to start a dagserver is using the docker run command, as shown in the following example

`docker run -d -p 65002:8080 -p 65003:2587 -e DAGSERVERURI=http://localhost:65002/ -e APP_JDBC_URL="jdbc:mysql://host.docker.internal:3306/scheduler?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true" -e APP_JDBC_USER=scheduler_user -e APP_JDBC_PASSWORD=password --name dagserver maximolira/dagserver:latest`

In order to use dagserver in this way, you need to have previously installed mysql (maria db) to configure the parameters. The details of the parameters are below.

* APP_JDBC_URL: Database connection url to be used as storage for the scheduler.
* APP_JDBC_USER: Database connection user to be used as scheduler storage.
* APP_JDBC_PASSWORD: Password of the database connection user to be used as storage for the scheduler.
* DAGSERVERURI: Backend service url. This variable is used by the front end to locate the corresponding backend. In development environment normally this variable points to localhost. In a productive environment you can point directly to the backend, or you can point to an intermediate system (api management).

If you prefer to use a docker compose file, continue with the following steps

### Step 1

Copy the docker-compose file included in the repository, to a path on your local machine, and then edit it, as follows

[docker-compose.yml](https://github.com/maximolira/dagserver/blob/main/docker-compose.yml)

To set up the core installation, you'll need a Quartz-compatible database. Currently, we provide scripts exclusively for the MySQL (MariaDB) database type. Keeping this in mind, and after editing the relevant environment variables, your docker-compose file should resemble the following



### Step 2

Run docker container.
In the path where the docker-compose file is located, execute the following command:
