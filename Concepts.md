* [Motivation](#motiviation-for-creating-ucvm-docker-images)
* [Terms](#terms)
* [Potential Benefits](#potential-benefits-of-using-docker)
* [Challenges Using Docker](#challenges-using-docker)
## Motivation for Creating UCVM Docker Images
SCEC's UCVM velocity model software is designed to run on Linux computers, and the software must be installed, compiled, and tested on the users system before routine use. We believe we can leverage computer virtualization to help users avoid the difficult UCVM installation process. This github repo contains codes and documents for a prototype version of UCVM distributed as docker images. 

## Terms
We call files with executable commands "images". We have posted UCVM images onto dockerhub
When we startup and image, and run the image, we call the running image a "container". The container includes SCEC's scientific software (UCV), as well as the operating system and other files needed to run the software.

## Potential Benefits of using Docker
An important benefit of the Docker version of UCVM model is they can be run, using Docker, on most modern computers. UCVM is designed to run on Linux systems, but through the use of Docker, UCVM can run on Mac, and Windows as well.

## Challenges using Docker
In order to use the Docker version of UCVM, users must (1) be comfortable using UCVM from the command line. Once the UCVM container is running, Users issues standard command line UCVM queries, such as "ucvm_query".

In addition, users must be comfortable invoking the container on their system. There is an expected directory structure, specificall, there should be a "/target" subdirectory in the location where the command is issued. Also, the Docker invocation includes parameters (--rm and -it) with single and double dashes, environment variable references $(pwd), and operating system level commands (e.g. mount, bind). Although the invocation looks complex, once the container is running, it works much like a previous UCVM installations.
