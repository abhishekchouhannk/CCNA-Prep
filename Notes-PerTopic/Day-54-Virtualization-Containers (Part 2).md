##### Containers
- Containers are software packages that contain an APP and all dependencies (Bins/Libs in the diagram) for the contained App to run.
	- Multiple Apps can run in a single container, but this is not how containers are usually used.
- Containers run on a Container Engine (i.e. Docker Engine)
	- The container engine is run on a host OS (usually Linux).
- Containers are lightweight (small in size) and include only the dependencies required to run the specific App.
###### - A **Container Orchestrator** is a software platform for automating the deployment, management, scaling etc. of containers.
	- **Kubernetes** (originally designed by Google) is the most popular container orchestrator.
	- **Docker Swarm** is Docker's container orchestration tool.
- In small numbers manual operation is possible, but large-scale systems (i.e. with Microservices) can require thousands of containers.

##### **Microservices Architecture** is an approach to software architecture that divides a larger solution into smaller parts (microservices).
- Those microservices all run in containers that can be orchestrated by Kubernetes (or another platform).


#### VMs VS Containers
![[Pasted image 20260401195923.png]]![[Pasted image 20260401195939.png]]

- VMs can take minutes to boot up as each VM runs its own OS.
- Containers can boot up in milliseconds.

- VMs take up more disk space (gigabytes).
- Containers take up very little space (megabytes).

- VMs use more CPU/RAM resources (each VM must run its own OS).
- Containers use much fewer CPU/RAM resources (shared OS).

- VMs are portable and can move between physical systems running the same hypervisor.
- Containers are portable; they are smaller, faster to boot up, and Docker containers can be run on nearly any container service.

- VMs are more isolated because each VM runs its own OS.
- Containers are less isolated because they all run on the same OS; if the OS crashes, all containers running on it are affected.

There is a major improvement toward the use of containers, especially with the rise of microservices, automation, and DevOps (the combination of Software Development and IT Operations), but VMs are still widely used today.