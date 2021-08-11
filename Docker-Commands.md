## Basic Docker Commands for this project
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
 docker rmi $(sudo docker images -q)
</pre>

## Delete all 'untagged/dangling' (<none>) images
<pre>
 docker rmi $(docker images -q -f dangling=true)
 docker rmi $(docker images -f dangling=true -q )
 docker rmi $(docker images -f dangling=true -q ) -f
</pre>
## Standard Build command - Avoid use of cached
 docker build --no-cache=true -t ucvm_cvmh:Thur1738 .

## Standard Invocation of UCVM Image into Docker Container.
The containerized version of ucvm assumes that the user will use a current_directory/target directory as the directory shared with the container.
 docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  ucvm_cvmh:Thur1738

## Git clone used to minimize number of files retrieved
 git clone --depth 1 --branch <tag_name> <repo_url>
 --depth 1 is optional but if you only need the state at that one revision, you probably want to skip downloading all the history up to that revision.