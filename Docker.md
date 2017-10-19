Docker

* Docker needs root to work (to create namesapce,cgroups etc) when launching new containers.
* by default docker daemon listens on a local unix socket called docker.sock in var/run.
* Instead of needing to be root we can grant normal users the ability to make and break containers without having to give them root by adding them  to the docker group.

* libcontainer is now the default execution driver on Docker instead of LXC.


Containers:-
* Every container shares a single common linux kerel in the host.
* container is an isolated and independent instance of user space(root file system,process trees,networking stacks etc).
* Each container can have it's own root file system,so its own (etc,dev,var etc),own process tress(PID),own network stack(like it's own IP Address and port range,own rooting table etc).
* This kind of isolation is accomplished via a feature of the Linux kernel called namespaces a vital component to building good containers.

Containers users kernel features like(Namespace,cgroups,capabilites).

Namespaces:-
* Linux kernel namespaces allows us to partition various aspects of the system including but not limited to process tree,networking,filesystems and mounts and user namespaces.
* usernamespace enables us to have user accounts that have root privilage inside a container but not outside of the container.

cgroups(control groups):
* less important and more of a nice to have for decent container system.
* cgroups allows us to group resources and apply limits.
* incase of containers we map containers to cgroups in a 1:1 mapping 
* cgroups allows us to set limits on how much CPU,memory,block IO that the container has access to.

Capabilites:-
* gives us fine grain control over what privileges a user or a process gets.
* capabilites take those privileges of the root user and break them down to small privileges and we assign those smaller privileges.




important thing to note is that the code within the running container is not updated. Another core principle of containers and microservices is that the code and configuration within a container is immutable. To put it another way: you don’t update a container, you replace it.

* USE ClT+PQ to exist interactive container(interactive container is when u use docker run -it [container name]

**Major Docker Components to make up a common single host non clustered Docker Environment**

**Docker Engine (another name for docker deamon):**
* It's the shipping yard itself.
*provides application infrastructure and runtime dependencies like root file system,network stacks,process hierarchies.variables,access to the kernel,resource allocation etc.
* central piece of Docker. It is a lightweight runtime that builds and runs your Docker containers.
* runtime consists of a daemon that communicates with the Docker client and execute commands to build, ship, and run containers.

**Docker Images:**
* images are read-only templates from which Docker containers are launched.
* using dockerfile you can create images[Dockerfile](https://github.com/Venkat5357/materials/wiki/Dockerfile)
* image consists of a series of layers.
* base image at the bottom has our rootfs(rootfile system).
* There's actually another layer below that sometimes.when we start a container there is actually a small bootfs exists below the rootfs and won't be there after container started.
* The higher layers of image always win when there are conflicts.
* Docker makes use of a union filesystem(mount) to combine these layers into a single image.
* Union filesystems allow files and directories of separate filesystems, known as branches, to be transparently overlaid, forming a single coherent filesystem.
* union mounts all these layers in the image are mounted as read-only and then an additional layer added on top when we launch a container which is the only writable layer. 
* Multiple versions of an image may be stored in the registry using the format image-name:tag.
* By default, the tag value is latest and typically refers to the latest release of the image.
* Images are stored on the host file system under var/lib/docker and then the name of the storage driver being used.


Docker Containers:-
* containers are like running instances of an image.
* you can think of images are like build time constructs and containers are like runtime constructs.
* Container optimizes OS images tend to have bare minium packages no GUI.
* 

**Docker Compose:**
* tool that allows you to define and run applications with one or more Docker containers.
* You define your set of containers in a YAML configuration file, and it manages the runtime configuration of the containers.

**Common commands for Docker Compose:-**

* up Create and start containers
* restart Restart services
* build Build or rebuild services
* scale Set number of containers for a service
* stop Stop services
* kill Kill containers
* logs View output from containers
* ps List containers

**Docker Hub:-**
* software-as-a-service (SaaS) registry service.
* You can search, manage, push, and pull images to this registry.
* The images can be manually pushed to the registry using the docker push command. Alternatively, they can be built when changes are pushed to a GitHub or Bitbucket repository.

Common Docker Hub commands
**Command 	Purpose**
* login 		Register or log in to a Docker registry
* search 		Search the Docker Hub for images
* pull 		Pull an image or a repository from a registry
* push 		Push an image or a repository to a registry
* logout 		Log out from a Docker registry
* tag 		Tag an image into a repository

**Docker Swarm:**
* Managing a cluster of docker engine.
* allows you to run a multi-container application on multiple hosts.
* It allows you to create and access a pool of Docker hosts using the full suite of Docker tools.
* 

**Docker-level commands:**

**docker ps**
* list all running containers, showing information on them including their ID, name, base image name, and port forwarding.

**docker images **
* list all images downloaded under local repository
[options] 
* --tree - list how images and layers are linked.

**docker build**
* used to build images from dockerfile
Syntax
* docker build  -t ImageName:TagName dir
Options
-t − is to mention a tag to the image
* ImageName − This is the name you want to give to your image.
* TagName − This is the tag you want to give to your image.
* Dir − The directory where the Docker File is present.

**docker pull [image name]**
* command pulls the container image from the remote repository and stores the definition locally.

**docker run**
* command starts a container based on a local or remote (e.g. DockerHub) container definition.

**docker port*
* command used to see the 

**Managing Ports:-**
* EX: docker run -p 8080:8080 -p 50000:50000 jenkins 
* The left-hand side of the port number mapping is the Docker host port to map to and the right-hand side is the Docker container port number.

**docker push**
* command publishes a built container definition to a repository, typically DockerHub.

**docker rmi docker rmi [OPTIONS] IMAGE [IMAGE...]**
* removes image from local repository.

**docker stop $(docker ps -aq)**
* To Stop all active running containers us docker stop $(docker ps -aq).

**Container-specific commands (commands take either a container ID or container Name as a parameter:)**

**docker stats [container name/ID] [container name/ID]**
* command will show the current load on each container specified – it will show CPU%, memory usage, and network traffic.

**docker logs [-f] [container name/ID]**
* command shows the latest output from the container. The -f option “follows” the output, much like a console “tail-f” command would.

**docker inspect [container name/ID]**
* command dumps all of the configuration information on the container in JSON format.(like exposed ports)

**docker port [container name/ID]**
* command shows all of the port forwarding between the container host and the container.
* Syntax : docker inspect Container/Image 

**docker exec [-i] [-t] [container name/ID]**
* command executes a command on the target container (-i indicates to run interactively, -t is pseudo-tty). 
* This command is very commonly used to get a container shell.
Ex : docker exec -it [container name/ID] sh

Once we understand this reference material, we can move onto standing up a Mongo container.

It’s as simple as: docker run -P -d --name mongodb mongo

**Some explanation:**

* the -P tells Docker to expose any container-declared port in the ephemeral range
* the -d says to run the container as a daemon (e.g. in the background)
* the –name mongodb says what name to assign to the container instance (names must be unique across all running container instances. If you don’t supply one, you will get a random semi-friendly name like: modest_poitras)
* the mongo at the end indicates which image definition to use 

**Common options for the docker run command**
Option 	Purpose
* -i 		Keep STDIN open even if not attached
* -t 		Allocate a pseudo-TTY
* -d 		Run container in background and print container ID
* --name 	Assign a name to the container
* -a            List container that you have run but now existed
* --rm 	        Automatically remove the container when it exits
* -e 		Set environment variable
* -P 		Publish all exposed ports to random ports on the host
* -p 		Publish a container’s port(s) to the specified host port
* -m 		Limit the memory