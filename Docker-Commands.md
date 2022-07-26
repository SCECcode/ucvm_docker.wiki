
## Docker Client Software
Docker is an open-source platform to build, ship, and run applications, whether on laptops, data center virtual machines, or the cloud with OS-level virtualization. 
- The official <a href="http://docs.docker.com">Docker documentation</a> 
- The <a href="https://docs.docker.com/engine/reference/commandline/images/">Docker images</a> to setup your docker installation and step through the quickstart guide.

## Basic Docker Commands
Look at the README.md in this project under miniucvm, and testucvm for a set of docker commands.

## manipulate the container
<pre>
 docker --help
 docker container
</pre>
## Inspect ENV set in image
<pre>
# first, get the images on your system and their ids
docker images
# use one of those ids to take a closer look
docker inspect image-id
# look out for the "Env" entries
</pre>

## Basic Docker Commands
<pre>
* This lists images and containers that will be removed with the command above
  docker ps -a
* This command builds a docker image and tages
  docker build --rm -t ucvm:06291139 .
  docker run -it ucvm:06291139
</pre>

## Kill all running container and Delete ALL images
<pre>
 docker system prune
 docker system prune -a -f --volumes
 docker kill $(docker ps -q)
 docker rm $(docker ps -a -q)
 docker rm -f $(docker ps -a -q)
 docker rmi $(docker images -q)
</pre>

## Delete all 'untagged/dangling' (<none>) images
<pre>
 docker rmi $(docker images -q -f dangling=true)
 docker rmi $(docker images -f dangling=true -q )
 docker rmi $(docker images -f dangling=true -q ) -f
</pre>
## Standard Build command - Avoid use of cached
 docker build --no-cache=true -t ucvm_cvmh:Thur1738 .

## Docker Client Configuration
On the Mac Docker client, there is a dashboard.

To build the bbp image, we ran out of memory during docker build.
To minimize, we modified the setup_inputs.txt to select only the
southern California region (and acceptance tests).

We also raised the max image size to 200Gb.
The resutling image, after first successful build was about 60GB.