**Docker-level commands:**

**docker ps**
* list all running containers, showing information on them including their ID, name, base image name, and port forwarding.

**docker build**
* used to define a container — it processes the Dockerfile and creates a new container definition. We’ll use this to define our microservice containers.

**docker pull [image name]**
* command pulls the container image from the remote repository and stores the definition locally.

**docker run**
* command starts a container based on a local or remote (e.g. DockerHub) container definition.

**docker push**
* command publishes a built container definition to a repository, typically DockerHub.