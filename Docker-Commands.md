## Docker Client Software
Docker is an open-source platform to build, distribute, and run applications, whether on laptops, data center virtual machines, or the cloud with OS-level virtualization. 
- The official <a href="http://docs.docker.com">Docker documentation</a> 
- The Docker <a href="https://docs.docker.com/engine/reference/commandline/images/">quickstart guide</a> 

## Getting Docker in a nutshell
- Download and install the Docker client from [Dockerhub Home Page](https://docker.com).
- Creates a Docker user account on [Dockerhub](https://hub.docker.com/).
- Log into [Dockerhub](https://hub.docker.com/). This enables access to Docker images on Dockerhub.
- Start the Docker client on a laptop. On a Mac, a Docker client is started by double clicking on the Docker icon (which is a whale) in the applications directory.


## Manipulate the container
<pre>
$ docker --help
$ docker container
</pre>
## Inspect an image
<pre>
# first, get the images on your system and their ids
$ docker images
# use one of those ids to take a closer look
$ docker inspect <image-id>
</pre>

## Basic Docker Commands
<pre>
# This lists images and containers
$ docker ps -a
# This command builds a Docker image with a tag and runs it
$ docker build --rm -t ucvm:06291139 .
$ docker run -it ucvm:06291139

# This command lists Docker images from Dockerhub under sceccode name space 
$ docker search sceccode/ucvm
# This command pulls a Docker image from Dockerhub to local host
$ docker pull <image-id>
</pre>

## Kill all running container and Delete ALL images
<pre>
$ docker system prune
$ docker system prune -a -f --volumes
$ docker kill $(docker ps -q)
$ docker rm $(docker ps -a -q)
$ docker rm -f $(docker ps -a -q)
$ docker rmi $(docker images -q)
</pre>

## Delete all 'untagged/dangling' (<none>) images
<pre>
$ docker rmi $(docker images -q -f dangling=true)
$ docker rmi $(docker images -f dangling=true -q )
$ docker rmi $(docker images -f dangling=true -q ) -f
</pre>
