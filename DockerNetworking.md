docker0 Bridge:
* when the Docker deamon starts on Our Docker host it create docker0 interface.
* It's a ethernet swith just one that's implemented entirely inside the linux kernel.
* each new container gets one interface automatically attached to the docker0 virtual bridge.

Exposing ports:
* basic way of allowing communication between containers and to the outside world is by exposing ports from our containers.
Use EXPOSE in docker file
docker run -p command 
