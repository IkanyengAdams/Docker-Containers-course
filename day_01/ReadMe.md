
# Day 01: Introduction to Docker and Containerization

## 1. Understanding Virtual Machines and Containers

Before understanding Docker, it is important to understand how applications run on physical servers and virtual machines.

### Virtual Machines (VMs)

A Virtual Machine is a software-based computer that runs on a physical machine using a Hypervisor.

A VM has its own:
- Operating system (Guest OS)
- CPU allocation
- Memory allocation
- Storage
- Applications and dependencies

A hypervisor is responsible for creating and managing virtual machines by allocating physical hardware resources.

Examples of hypervisors:
- VMware ESXi
- Microsoft Hyper-V
- Oracle VirtualBox
- KVM

### Containers

Containers provide an isolated environment in which applications can run with their required dependencies.

Unlike virtual machines, containers do not require a separate guest operating system for every application.

Instead, containers share the host operating system's kernel while maintaining isolated environments.

Containers can run on:
- Physical servers (bare-metal infrastructure).
- Virtual machines.
- Cloud-based virtual machines, such as AWS EC2 instances.

### VM vs Container

| Virtual Machine | Container |
|---|---|
| Has its own guest OS | Shares the host OS kernel |
| Generally consumes more resources | Generally lightweight |
| Takes longer to start | Usually starts quickly |
| Uses a hypervisor | Uses a container runtime |
| Contains a complete OS environment | Uses an image containing the application and required user-space dependencies |

**Important:** Containers are not completely independent operating systems. They share the host kernel, which is one of the main reasons they are lightweight.

## 2. Why Are Containers Lightweight?

Containers are lightweight because they do not need to boot a separate operating system for every application.

Instead, they use container images containing:
- Application code.
- Runtime environments.
- Required libraries.
- System utilities and dependencies.
- Configuration files.

Docker uses image layers to efficiently store and reuse common components.

For example, multiple containers can use the same underlying image layers without needing separate copies of every file.

This makes containers:
- Portable.
- Faster to start.
- Easier to distribute.
- More resource-efficient than traditional VMs in many workloads.

## 3. Docker Application Lifecycle

The typical Docker workflow follows these steps:

1. Write a Dockerfile containing instructions for building an image.
2. Build the Docker image using the Dockerfile.
3. Run the image to create a container.
4. Manage the running container using Docker commands.
5. Push the image to a container registry when you want to distribute it.

### Understanding the workflow

Dockerfile → Docker Image → Docker Container

- Dockerfile: Instructions used to build an image.
- Image: A packaged, read-only template containing the application and its dependencies.
- Container: A running or stopped instance created from an image.

For example:

```bash
# Build an image from a Dockerfile
docker build -t my-app:v1 .

# Run a container from the image
docker run -d --name my-container my-app:v1
```

## 4. Docker Engine

Docker Engine is the core technology responsible for building and running containers.

It includes the Docker daemon, Docker API and Docker CLI.

The Docker daemon manages Docker objects such as:
- Images.
- Containers.
- Networks.
- Volumes.

### Understanding availability

In a traditional single-host Docker setup, the Docker daemon is a critical component.

If the daemon becomes unavailable:
- You cannot issue new management operations through it.
- Running containers may continue running depending on the failure and host configuration.
- If the underlying host fails, its containers will also become unavailable.

Therefore, the Docker daemon and the underlying host are important components to monitor in production environments.

## 5. Key Takeaways

- Containers can run on physical servers or virtual machines.
- Containers share the host operating system's kernel.
- Virtual machines require their own guest operating systems.
- Docker packages applications and their dependencies into images.
- Docker images are used to create containers.
- Docker Engine manages the container lifecycle.

