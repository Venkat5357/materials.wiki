Docker File:- 
* create your own Docker images using docker file.
* simple text file for specify instructions one at a time,from top to bottom and left to right.
* used # for comments.

* Please note that the name of the file has to be "Dockerfile" with "D" as capital.

Some Dockerfile Instructions:-
* FROM 			ubuntu 			- tell docker from which base image you want to base your image from. and every dockerfile starts with FROM.

* MAINTAINER  	venkatesh@gmail.com -  person who is going to maintain this image
* MAINTAINER can go anywhere in the dockerfile.

* RUN  
* used to run instructions against the image.
* every run command creates a new layer in our image.
* to avoid creating new layers for every instruction you can combine those instructions.
Example:-
* Use && to combine multiple run commands in single line [ex: RUN apt-get update && apt-get install -y]
* if you the you want to spread to multiple lines use \ after command
[ex: RUN apt-get update && apt-get install -y \
         apache2 && apt-get vim]

* 


* CMD - used to execute a command at runtime when the container is executed.
* syntax : CMD command param1 ex: CMD [“echo” , “hello world”] 

ENTRYPOINT : command can also be used to execute commands at runtime for the container
* Syntax : ENTRYPOINT command param1 

ENV command is used to set environment variables in the container.
* syntax : ENV key value 

ADD
* 

WORKDIR: command is used to set the working directory of the container.
* Syntax : WORKDIR dirname (The new working directory. If the directory does not exist, it will be added).