Welcome to the profile wiki!

# Assignment Instructions

## Part A

### Distinctions between Bare Metal, Virtualization, and Containerization

- Explored the distinctions between bare metal, virtualization, and containerization.

### Hosting a Website on Azure

1. Demonstrated how to host a website using a default profile website on Azure.

2. Created a virtual machine (VM) on Azure and added the web server role.

3. Set up the website on IIS and copied the website files to the web folder.

4. Accessed the website using the VM's public IP address after opening port 80 for hosting the site.

## Part B

### Introduction to Docker

- Introduced container engines, with Docker being the focus.

- Installed Docker and learned about Docker registry, images, containers, and Dockerfiles.

- Practiced searching for images from the Docker registry and using them in projects.

- Created a Dockerfile and built a custom image.

- Ran multiple containers from the custom image.

- Discussed the role of an orchestrator in managing container workloads.

## Assignment

### Step 1: Install Docker

If you haven't installed Docker on your PC yet, you can download and install it from the official Docker website based on your operating system:

- For Windows: [Docker for Windows Installation](https://docs.docker.com/docker-for-windows/install/)

- For macOS: [Docker for macOS Installation](https://docs.docker.com/docker-for-mac/install/)

- For Linux: [Docker Engine Installation](https://docs.docker.com/engine/install/)

### Step 2: Clone and Deploy the Profile Website on Docker

Open a terminal or command prompt, and execute the following commands:

```bash
# Clone the profile website repository
git clone https://github.com/itaobong/profile.git

# Navigate to the cloned repository
cd profile

# Build a Docker image from the Dockerfile in the repository
docker build -t profile-website .

# Run a Docker container based on the created image and expose port 80
docker run -d -p 8080:80 --name yaya-profile profile-website
```
The detailed website repository and the Dockerfile is available at [https://github.com/itaobong/profile](https://github.com/itaobong/profile)

Now, you should have the profile website up and running in a Docker container. You can access it by opening your web browser and entering `http://localhost:8080` in the address bar.

### Step 3: Create 5 Containers with Unique Names

To create five containers with unique names based on the same image, execute the following commands:

```bash
docker run -d -p 8081:80 --name yaya-1 profile-website
docker run -d -p 8082:80 --name dada-2 profile-website
docker run -d -p 8083:80 --name bart-3 profile-website
docker run -d -p 8084:80 --name collins-4 profile-website
docker run -d -p 8085:80 --name kemi-5 profile-website
```

Now you have five containers running the profile website, each accessible through different ports (8081 to 8085). You can access each of them by entering `http://localhost:<port>` in your web browser, replacing `<port>` with the respective port number (8081 to 8085).

### Step 4: Pull and Run an Ubuntu Container

To pull the Ubuntu image and run a container in interactive mode, execute the following commands:

```bash
# Pull the Ubuntu image from Docker Hub
docker pull ubuntu

# Run an interactive Ubuntu container
docker run -it --name ubuntu-container ubuntu /bin/bash
```

You will now be inside the Ubuntu container with a shell prompt. You can try out various Linux commands and explore the Ubuntu environment within the container.

Remember to complete these assignments before our next session. If you encounter any issues or have any questions, feel free to ask. Happy learning!
