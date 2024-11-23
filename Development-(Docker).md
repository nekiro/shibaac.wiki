#### 1. Install Docker

Before you start, you need to have Docker installed on your machine. Download it from [Docker's official website](https://www.docker.com/products/docker-desktop).

#### 2. Setup Database

This will pull the image, and start the database with the settings you've defined in the docker-compose.yml and .env file.

#### 3. Initialize and Seed Database with Docker

To setup website and seed the database:

```bash
docker-compose up -d
```

Once you've set up your database with Docker, you can also run the entire development environment inside a Docker container.

This will start the development server inside a Docker container, ensuring all dependencies and environment configurations are consistent across all developer setups.

### Access the Development Server

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Stopping the Development Server

To stop the server and associated services:

```bash
docker-compose down
```

Note:
When using Docker, make sure you've adjusted the .env file accordingly to match the database host, user, and password to the Docker setup (usually host will be the service name from docker-compose, in this case database).##
