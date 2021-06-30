## Basic Docker Commands for this project
[[miniucvm/README.md]]

[[../testucvm/README.md]]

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