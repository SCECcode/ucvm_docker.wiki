## Basic Docker Commands for this project
Look at the README.md in this project under miniucvm, and testucvm for a set of docker commands.
<pre>
manipulate the container

docker --help
docker container

cleanup images

docker rmi $(docker images -f dangling=true -q )
docker rmi $(docker images -f dangling=true -q ) -f

docker rmi py3ucvm 
docker rmi mpihuisu/py3ucvm:1.0 -f 

deep cleaning images & volumes

docker rm -f $(docker ps -a -q)
docker system prune -a -f --volumes
docker volume rm target

</pre>
## Inspect ENV set in image
<pre>
# first, get the images on your system and their ids
$ docker images
# use one of those ids to take a closer look
$ docker inspect image-id

# look out for the "Env" entries
</pre>

## Basic Docker Commands

<pre>
# This removes docker files on your computer saves space
docker system prune
# This lists images and containers that will be removed with the command above
docker ps -a
# This command builds a docker image and tages
docker build --rm -t ucvm:06291139 .
docker run -it ucvm:06291139
</pre>