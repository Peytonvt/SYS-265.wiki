# Tech Journal: Docker Project
Peyton Pajak-Leavy

SYS-265:

## Introduction
This tech journal documents the process of setting up a Docker environment on a Ubuntu 22.04 LTS. The environment will contain a nginx web server and a backend PostGres database. To achieve this we will use the `docker compose` command in combination with a `docker.compose.yaml` file. 

## Virtualization Platform
We'll be using VMware vCenter as our virtualization platform for this lab configuration.

## Components
Our virtual infrastructure consists of:
- **docker01-peyton**: Ubuntu 22.04 LTS cloud server serving as the Docker host.
- **mgmt01-peyton**: A Windows 2019 Server acting as a Management server to control nodes on the network. 

## Configuration Steps
### 1. Create Configuration Files:
```
mkdir docker_project1
```
> Make a directory for your docker project, name it whatever you'd like.
```
cd docker_project1
```
> Change directory to project dir. 
```
nano docker-compose.yml
```
> Create your [docker-compose.yml](https://github.com/Peytonvt/SYS-265/blob/master/docker-compose.yml) file 
```
version: '.93'

services:
  web:
    image: nginx:latest
    ports:
      - "8000:80"
    volume: 
      - ./nginx.conf:/etc/nginx/nginx.conf:ro

  db:
    image: postgres:latest
    environment:
      POSTGRES_USER: peyton
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydatabase
    ports:
      - "5432:5432"
```
> Specify your own environment variables and ensure you are using the correct port.
``` 
nano nginx.conf
```
> Create your [nginx.conf](https://github.com/Peytonvt/SYS-265/blob/master/nginx.conf) configuration file
```
worker_processes 1;

events { worker_connections 1024; }

http {
    sendfile on;

    server {
        listen 80;

        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
    }
}
```
> Specify your correct port and locations for nginx

### 2. Docker Compose:
- Now that we have configured the proper files for nginx & postgres, we must build the containers using docker compose. Make sure to run this command in the projects main dir. 
```
docker compose up -d --build
```

### 3. Container Access:
- In order to ensure on docker containers are running correctly, we need to use the docker ps command
```
docker ps
```
> This will show the running docker images, if configured correctly you should see two containers running. 
- In order to access our containers we will need to install psql, which will allow us to access our database on the clientside. 
```
sudo apt install postgresql-client
```
> This will install the psql client on your machine
- To access our Nginx webserver, head to your specified domain name within your given browser. 
```
docker01-peyton:8000
```
> If configured correctly, you should see the default nginx homepage.
- Accessing your database using, postgresql
```
psq -h localhost -U peyton -d mydatabase
```
> Upon entering the correct password, you will see the command line for your database. 

## Testing and Validation
- If you can make a connection to your nginx home page via a web browser and can connect to your database using a command line, congratulations! You have now successfully configured a docker container enrolment with a front-end web server and a back-end database!
- Use the following commands for testing and validation:
```
docker version 
```
```
docker compose version
```
> Use the commands to ensure docker and docker-compose are installed on the correct versions. 
```
psql --version
```
> Ensure psql is properly installed. 
## Conclusion
After completing this project, we will have successfully configured a Docker environment on our Unbuntu 22.04 LTS machine. This environment contains an Nginx web server as well as a PostgreSQL database. This setup lays the groundwork for efficiently running and managing docker containers. 

## Future Considerations
In future configurations, we may explore more advanced Docker features, such as Docker swarm, Docker security, and Docker networking concepts like overlay networks. 