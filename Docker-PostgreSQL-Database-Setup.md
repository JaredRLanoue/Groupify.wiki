# Setup Database

This guide will walk you through the steps to set up and start the PostgreSQL database container for our Django project, using Docker and Docker Compose.

## Prerequisites

- Docker - [Download](https://www.docker.com/products/docker-desktop/)
- Docker Compose (Should be included within your Docker download)
- Clone or download the project repository
- TablesPlus - [Download](https://tableplus.com/download)


## 1. Start the Docker container

Navigate to the root directory of your Django project in the terminal, and run the following command to start the Docker container:

```
docker-compose up -d
```

This command will start the PostgreSQL container in the `docker-compose.yml` file, in detached mode (meaning it doesn't take over your terminal session and runs in the background).


## 2. Verify the container status

Run the following command to verify that the container is running:

```
docker ps
```

This command will list all of the currently running containers on your system. You should see a container with the name `groupify_db_1`, which corresponds to the PostgreSQL container.


## 3. Connect to the database

To connect to the database using TablePlus, follow these steps after starting the docker container:

1. Open TablePlus and click the "Create a new connection" or "+" button
2. Select "PostgreSQL" as the database type
3. Enter the following connection details:
   - Host: `localhost`
   - Port: `5432`
   - User: `user`
   - Password: `password`
   - Database: `groupify_db`
4. Click "Test" or ensure the connection is valid, then click "Connect"

You should now be connected to the PostgreSQL database and able to view and manage the database tables and data.


## 4. Stop the container and connection to database

To stop the Docker container and end your database connection, run the following command in the terminal:

```
docker-compose down
```

This command will stop and remove the container defined in the `docker-compose.yml` file.

That should be everything you need to start and end the docker container for our Django database! As time goes on and we create data models, the tables will be populated within our PostgreSQL database and viewable on TablesPlus. Any other questions feel free to message me.

