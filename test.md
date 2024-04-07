# Tech Journal: Containerization with Docker
Peyton Pajak-Leavy

SYS-265:

## Introduction
This tech journal documents the process of setting up a Docker environment on a Ubuntu 22.04 LTS titled docker01-peyton. The lab involves configuring networking, installing Docker, Docker Compose, and running various Docker containers, including setting up a WordPress installation using Docker Compose.

## Virtualization Platform
We'll be using VMware vCenter as our virtualization platform for this lab configuration.

## Components
Our virtual infrastructure consists of:
- **docker01**: Ubuntu 22.04 LTS cloud server serving as the Docker host.

## Configuration Steps
### 1. Networking Configuration:
- Configure static IP address using netplan in `/etc/netplan/00-installer-config.yaml`.
- Update `etc/hostname/` to save the new hostname.
- Manually update the hostname and the hosts file.

### 2. Docker Installation:
- Install Docker on Ubuntu 22.04 LTS using the official Docker installation guide.

### 3. Docker Compose Installation:
- Install Docker Compose on Ubuntu 22.04 LTS using the official Docker Compose installation guide.

### 4. Dockerized WordPress:
- Use Docker Compose to set up a WordPress installation, including operating system, software, and database dependencies, using the `awesome-compose` GitHub repository.

## Testing and Validation
- Perform various tests to ensure Docker installation, Docker Compose installation, and Dockerized WordPress setup are functioning correctly.

## Conclusion
After completing this lab, we have successfully configured a Docker environment on an Ubuntu 22.04 LTS machine and set up a basic WordPress installation using Docker Compose command. This infrastructure provides a platform for running and managing containerized applications efficiently.

## Future Considerations
In future configurations, we may explore more advanced Docker features, such as Docker swarm, Docker security, and Docker networking concepts like overlay networks. Additionally, further optimization and automation of Docker setups could be considered to improve efficiency and scalability.