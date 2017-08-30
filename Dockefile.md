Docker File:-
* create your own Docker images using docker file.
* Please note that the name of the file has to be "Dockerfile" with "D" as capital.

Some Dockerfile Instructions:-
* FROM 			ubuntu 			- tell docker from which base image you want to base your image from.
* MAINTAINER  	venkatesh@gmail.com -  person who is going to maintain this image
* RUN  - used to run instructions against the image

Instruction Commands :-
* CMD Instruction (CMD) - used to execute a command at runtime when the container is executed.
* syntax : CMD command param1 ex: CMD [“echo” , “hello world”] 

ENTRYPOINT : command can also be used to execute commands at runtime for the container
* Syntax : ENTRYPOINT command param1 

ENV command is used to set environment variables in the container.
* syntax : ENV key value 

WORKDIR: command is used to set the working directory of the container.
* Syntax : WORKDIR dirname (The new working directory. If the directory does not exist, it will be added).