### Objective

Install and configure Docker Engine and Docker Compose on the Arch Linux host.

---
## 1. Install Docker Engine and Docker Compose

```bash
sudo pacman -Syu docker docker-compose
```

---
## 2. Enable and Start Docker Engine

```bash
sudo systemctl enable --now docker.service
```

Verify the service status:

```bash
systemctl status docker.service
```

> [!NOTE]
> Docker automatically manages firewall and forwarding rules for its bridge networks. These rules may affect existing libvirt networks.

---
## 3. Create the Container Infrastructure Directory

Create a centralized directory for Docker Compose projects:

```bash
sudo mkdir -p /opt/containers
```

Verify the directory:

```bash
ls -ld /opt/containers
```

> [!NOTE]
> The individual project directories will be created during their respective deployment procedures.

---
## 4. Verify Container Execution

Download and execute the official Docker test container:

```bash
sudo docker run --rm hello-world
```

Expected result:

```text
Hello from Docker!  
This message shows that your installation appears to be working correctly.
```

> [!NOTE]
> The `--rm` option automatically removes the test container after execution.

---
## 5. Verify Docker Networking

List the available Docker networks:

```bash
sudo docker network ls
```

---
## Key Concepts

### Container
A container is an isolated application environment that includes the software and dependencies required to execute an application while sharing the host operating system kernel.
Unlike a virtual machine, a Linux container does not require a dedicated guest operating system or kernel.

### Docker Engine
Docker Engine is a container platform responsible for creating, executing and managing containers, images, networks and volumes.

### Docker Daemon
The Docker daemon (`dockerd`) is a background service that manages Docker resources and processes requests received through the Docker API.

### Docker CLI
The Docker CLI (`docker`) is the command-line interface used to communicate with the Docker daemon and manage container resources.

### Docker Image
A Docker image is a read-only application template containing the software, dependencies and filesystem layers required to create a container.

### Docker Compose
Docker Compose is a tool for defining and managing containerized applications using declarative YAML configuration files.
A `compose.yaml` file can define containers, networks, volumes, environment variables and restart policies.

### containerd
containerd is a container runtime responsible for managing container images and container execution lifecycles.

### runc
runc is a low-level OCI-compatible runtime responsible for creating and executing containers using Linux kernel isolation mechanisms.

### Docker Bridge Network
A Docker bridge network provides virtual network connectivity between containers and the host.
Docker uses virtual network interfaces, routing, NAT and firewall rules to manage container connectivity.

### Docker Volume
A Docker volume provides persistent storage managed by Docker, allowing application data to survive container removal and recreation.