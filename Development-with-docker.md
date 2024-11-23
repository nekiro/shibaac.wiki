## Development with docker
Docker is a containerization tool that allows you to package up an application and its dependencies in a standardized way for software development. This is ideal for development, testing, and production stages as it ensures consistent environment setups.

Database with Docker
Instead of manually setting up a database with services like XAMPP or WAMP, you can utilize Docker to streamline the setup. This is particularly beneficial because it ensures everyone on the team is using the exact same environment configuration, eliminating the "works on my machine" problem.

Steps:
Install Docker

Before you start, you need to have Docker installed on your machine. Download it from [Docker's official website](https://www.docker.com/products/docker-desktop).

Setup Database

This will pull the MySQL 5.7 image, and start the database with the settings you've defined in the docker-compose.yml and .env file.

Initialize and Seed Database with Docker

To setup and seed the database:

```bash
docker-compose up -d
```

Once you've set up your database with Docker, you can also run the entire development environment inside a Docker container.
This will start the development server inside a Docker container, ensuring all dependencies and environment configurations are consistent across all developer setups.

Access the Development Server

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

Stopping the Development Server

To stop the server and associated services:

```bash
docker-compose down
```

Note:
When using Docker, make sure you've adjusted the .env file accordingly to match the database host, user, and password to the Docker setup (usually host will be the service name from docker-compose, in this case database).##
