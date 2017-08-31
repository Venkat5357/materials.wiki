**Docker File**
* create your own Docker images using docker file.
* simple text file for specify instructions one at a time,from top to bottom and left to right.
* used # for comments.
* every instruction in docker file creates a new layer in our image.
* to avoid creating new layers for every instruction you can combine those instructions.
* Please note that the name of the file has to be "Dockerfile" with "D" as capital.

***Some Dockerfile Instructions:-**
* FROM  			
* tell docker from which base image you want to base your image from. and every dockerfile starts with FROM.
* Syntax Ex : FROM Ubuntu

**MAINTAINER**
*  person who is going to maintain this image.
* MAINTAINER can go anywhere in the dockerfile.
* Syntax Ex : MAINTAINER  venkatesh@gmail.com

**RUN**
* it's a build time instruction.
* used to run instructions against the image.
* every run instruction in docker file creates a new layer in our image.
* used to install apps to images.
* to avoid creating new layers for every instruction you can combine those instructions.
Example:-
* Use && to combine multiple run commands in single line [ex: RUN apt-get update && apt-get install -y]
* if you the you want to spread to multiple lines use \ after command
[ex: RUN apt-get update && apt-get install -y \
         apache2 && apt-get vim]

**CMD**
* similar to RUN but used to execute a command at runtime when the container is executed.
* There can be one CMD instruction per Dockerfile.(we can specify more but only the lastone will be effective).
* runs commands inside the container when it's launched.
* if we specify a command at runtime on the docker run command this overrides any CMD instructions we specified in the Dockerfile.
* CMD instructions take 2 styles of input either Shell form or Exec Form
* (Shell form): commands are expressed the same way as shell commands.
* commands get prepended to "/bin/sh -c".
* you can use CMD echo $var1 - 

**(Exec Form): **
* pass CMD formatted like a JSON array.
* syntax : CMD ["command" ,"arg1"] ex: CMD [“echo” , “hello world”] - Exec form

**ENTRYPOINT**
* command can also be used to execute commands at runtime for the container.
* better and preferred method of specifying the default app to run inside of a container.
* Entrypoint can't be overridden by specifying commands on the command line at runtime with the docker run command.
* Anything we specify at the end of docker run command at runtime to run inside or our container it's gets interpreted as arguments to the ENTRYPOINT instruction. 
* if ENTRYPOINT Specified CMD instructions in the dockerfile also get interpreted as arguments so long as we specify them in exact form.
* Syntax: ENTRYPOINT["command" ,"arg1"] 

**ENV** 
* command is used to set environment variables in the container.
* syntax: ENV key value  ex: ENV name=venkatesh

**EXPOSE**
* EXPOSE command is used to associate a specified port to enable networking between the running process inside the container and the outside world (i.e. the host).
Syntax: EXPOSE [port] Ex: EXPOSE 8080

**VOLUME:**
* The VOLUME command is used to enable access from your container to a directory on the host machine 
* specify a directory within a container and store any data written to that location outside of the container's union file system.
* Basically, store the data in a directory on the Docker host's file system.
* Even if the container gets stopped or even deleted the data persists, as it's decoupled from the container.
EX : VOLUME /data - this will make the data directory in any containers launched from images build with this dockefile store their data in the Docker host's file system.
* VOLUME instruction from within a dockerfile doesn't allow us to do a host mount(where we mount a file or a directory from the host into a container).
* to delete volume use docker rm -v 

**COPY**
* COPY only supports the basic copying of local files into the container.
* while ADD has some features (like local-only tar extraction and remote URL support) that are not immediately obvious. Consequently, the best use for ADD is local tar file auto-extraction into the image, as in ADD rootfs.tar.xz /.

**ADD**
* ADD command gets two arguments: a source and a destination.
* basically copies the files from the source on the host into the container's own file system at the set destination.
* however, the source can also be URL (e.g. http://github.com/user/file/), then the contents of the URL are downloaded and placed at the destination.
Example:
* Usage: ADD [source directory or URL] [destination directory]
* EX : ADD /my_app_folder /my_app_folder



**WORKDIR**
* command is used to set the working directory of the container.
* Syntax : WORKDIR dirname[Ex: WORKDIR /test] (The new working directory. If the directory does not exist, it will be added).

**USER**
* USER directive is used to set the UID (or username) which is to run the container based on the image being built.
Syntax: USER [UID] - EX: USER 751