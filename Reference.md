* [Current UCVM Docker Images](#current-ucvm-docker-images)
* [Running a UCVM Docker Image](#running-a-ucvm-docker-image)
* [Contents of ucvm_docker repo](#contents-of-repo)
* [ucvm_v21_10](#ucvm_v21_10)
* [Docker Client Software](#docker-client-software)
* [Basic Docker Commands](#basic-docker-commands)
* [Docker Client Configuration](#docker-client-configuration)

## Current UCVM Docker Images
1. sceccode/ucvm_227_cencal:0710   (24.2GB)
2. sceccode/ucvm_227_wfcvm:0710   (6.3GB)
3. sceccode/ucvm_227_albacore:0710   (6.13GB)
4. sceccode/ucvm_227_cca:0710  (19.5GB)
5. sceccode/ucvm_227_cvlsu:0710   (6.13GB)
6. sceccode/ucvm_227_ivlsu:0710   (6.13GB)
7. sceccode/ucvm_227_cvms:0710   (6.95GB)
8. sceccode/ucvm_227_cvmh:0710   (9.88GB)
9. sceccode/ucvm_227_cvmsi:0710   (10.4GB)
10. sceccode/ucvm_227_cvms5:0710   (9.49G)

## Running a UCVM Docker Image
The containerized version of UCVM assumes that the user will use a <current_directory>/target directory as the directory shared that is with the container.

Then:
1. Select a directory where they want to run ucvm_docker
2. Create a subdirectory called "target". (e.g. mkdir target)
3. Start the docker client on the user computer.
4. Log into dockerhub so their docker client has permisson to downloads images from there
4. Run the docker image, and mount the shared "target" subdirectory, with this command:
<pre>
 docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  sceccode/ucvm_1210_cvms5:11071611
</pre>

If the image is not on the users computer, docker will retrieve it from docker hub and run it on the user computer. Once started, the terminal window where this command was issued, will change to a linux command line, and ucvm program will be installed in the resulting linux environment.

