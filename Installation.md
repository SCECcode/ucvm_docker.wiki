## Installation

Running UCVM Docker images requires setting up a local Docker environment. 

### Docker Quickstart

* User downloads and installs the Docker client from [Dockerhub Home Page](https://docker.com) on their computer (Mac,Windows,Linux)
* User creates a Docker user account on [Dockerhub](https://hub.docker.com/)
* User goes to Dockerhub and log into dockerhub. This enables them to access docker images on dockerhub
* User starts Docker client on their laptop. On a Mac, a Docker Client is started by double clicking on the Docker Icon (which is a whale) in the applications directory.

### Overview of Running an UCVM Docker Image

* User open a terminal window on their local computer and go to a directory where you will run UCVM
* User creates a "target" directory where files will be accessible even after container exits. This "target" subdirectory will be used for exchanging files between the UCVM Container and the Users computer system.
<pre>
$ mkdir target
</pre>
* User can look up UCVM Docker images available on the dockerhub and select the image that match their target cvm
<pre>
$ docker search sceccode/ucvm
</pre>
* Download the UCVM Docker image from the Dockerhub and start the container using the docker run command below. Docker will then look on your local system for the specific image "sceccode/ucvm_227_cvms5:0710" and it will look on Dockerhub and retrieve it from there when the image is not found locally. The image is about 6GB so download time might be minutes or longer depending on network bandwidth. 
<pre>
- docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  sceccode/ucvm_227_cvms5:0710
</pre>
* The images starts and users sees a Linux bash shell command line prompt in directory: /app/target

### Example UCVM Docker Image Use Case

The UCVM Docker image contains a small test program that the user can run to confirm the image is working properly on their laptop.
* User goes to Dockerhub and log into dockerhub. This enables them to access docker images on dockerhub
[Dockerhub Home Page](https://hub.docker.com/)
* User starts Docker client on their laptop. On a Mac, a Docker Client is started by double clicking on the Docker Icon (which is a whale) in the applications directory.
* User moves to ucvm_docker directory on their Laptop, and creates a subdirectory. This "target" subdirectory will be used for exchanging files between the UCVM Container and the Users computer system.
<pre>
cd /Users/maechlin/ucvm_docker
mkdir /Users/maechlin/ucvm_docker
ls /Users/maechlin/ucvm_docker/target
</pre>
* Start UCVM Docker Image using docker "run" command. The docker run command below define how the "target" directory is shared (mounted) by the container and the users computer, and it specifies the UCVM Docker image to run as "sceccode/ucvm_227_cvms5:0710".
<pre>
$ docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  sceccode/ucvm_227_cvms5:0710
</pre>
This will download the docker image from Dockerhub. The UCVM docker images are 15 to 30 Gb in size. This means that the first time the user tries to run the Docker image, the image must be downloaded from Dockerhub to their computer. Depending on their network speed, this download process can take 10minutes to 1 hour. However, after the image is downloaded the first time, it will be cached on the users computer, and it will start-up immediately without being downloaded again.
<pre>
Unable to find image 'sceccode/ucvm_227_cvms5:0710' locally
0710: Pulling from sceccode/ucvm_227_cvms5
72a2451028f1: Already exists 
4f4fb700ef54: Pull complete 
beff868b5feb: Pull complete 
89e37b19917a: Pull complete 
36b0d9d8658d: Pull complete 
b77fe9f7c5f1: Pull complete 
42b58887d3ab: Pull complete 
4a21b6597a6c: Pull complete 
e9c17f4fa502: Pull complete 
228bad3451f1: Pull complete 
ff6ff1951af4: Pull complete 
fd425e1f839d: Pull complete 
6ee4d64987bc: Pull complete 
6c005e4db663: Pull complete 
791fc1611728: Pull complete 
c6c51eece20a: Pull complete 
ed5815078afe: Pull complete 
8799738e2164: Pull complete 
2ff7a9b6857e: Pull complete 
99e734ad444b: Pull complete 
3757f7ddf1eb: Pull complete 
984e40380643: Pull complete 
d653340e1f3c: Pull complete 
87545668baf8: Pull complete 
9fde9008ffd0: Pull complete 
c89f4eaf5bff: Pull complete 
9cbb7f4ec273: Pull complete 
Digest: sha256:66478363917921e3811d926d2be99db1c8eda34cddc51084e683ce6c8cec506d
Status: Downloaded newer image for sceccode/ucvm_227_cvms5:0710
</pre>
* When the image download is complete, the terminal window where the user invoked the "docker run...." command will present a Linux command line, like this:
<pre>
(Python2) [maechlin@0ab6b1fb9ae6 target]$ 
</pre>
This indicates that the UCVM docker image is running. The Python2 indicator is shown because the UCVM plotting routines use Python2 packages. The main UCVM executable is a C language executable, and does not require Python.

The UCVM docker image uses the "target" directory (created above) to transfer files from inside the Docker container to the Users laptop. Files that are created, or written, in the "target" directory will be preserved on the users laptop after the Docker image exits. Images can be written to other directories in the Docker container, but they will not be preserved after the user stop running the Docker image.

The following steps, move the test programs from their place in the Docker image, into the "target" directory, run the following commands.
* Confirm that the user is running the Docker image, and their working directory is "/app/target". Run the Print Working Directory (pwd) command on the commnand line, like this:
<pre>
(Python2) [maechlin@1a1dea59d47e target]$ pwd
/app/target
</pre>
* At the command line prompt at: /app/target, the user can run a ucvm_query test query
<pre>
(Python2) [maechlin@1a1dea59d47e target]$ ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvms5 < /app/test_latlons.txt
Using Geo Depth coordinates as default mode.
 -118.0000    34.0000      0.000    284.191    580.043      cvms5   1857.303    910.278   2061.182       none      0.000      0.000      0.000      crust   1857.303    910.278   2061.182
 -118.0000    34.0000     50.000    284.191    580.043      cvms5   1924.967    949.979   2080.163       none      0.000      0.000      0.000      crust   1924.967    949.979   2080.163
 -118.0000    34.0000    100.000    284.191    580.043      cvms5   1992.631    989.680   2098.196       none      0.000      0.000      0.000      crust   1992.631    989.680   2098.196
 -118.0000    34.0000    500.000    284.191    580.043      cvms5   2533.943   1307.287   2212.444       none      0.000      0.000      0.000      crust   2533.943   1307.287   2212.444
 -118.0000    34.0000   1000.000    284.191    580.043      cvms5   3097.641   1779.642   2312.024       none      0.000      0.000      0.000      crust   3097.641   1779.642   2312.024
</pre>
This (1) inputs an example input file "test_latlons.txt" to ucvm_query, (2) references a ucvm configuration file in the image located at "/app/ucvm/conf/ucvm.conf", and (3) specifies that the model to be queried is "cvms5".

UCVM_query runs and prints the results to the screen. To save the results, users can redirect the outputs to a file this way:
<pre>
(Python2) [maechlin@1a1dea59d47e target]$ ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvms5 < /app/test_latlons.txt > /app/target/cvms5_test_latlons.tx
</pre>
This will output a file to the "target" directory. This file will be accessible on the Users computer even after the Docker image exits.

Information on how to interrept the UCVM_query results are provided on the main [UCVM Documentation](https://github.com/SCECcode/ucvm/wiki)

## Additional Users notes:   
* Users can create your own test_latlons.txt in your "target" directory, and this file will preserved after the Docker image exits.
* Files saved to "target" will be saved after container exits. So put any input or outputs in the "target" directory.
* If you edit the /app/ucvm/conf/ucvm.conf file, since that file is in the container file system, file edits will be lost when the container exits.

## Simple tests
Instructions for a simple test of the container.
Using the terminal window in which the docker container is running, simple test this way:
<pre>
bash-4.2# pwd
/app/target
cp /app/basic_query.txt .
cp /app/test_latlons.txt
cat basic_query.txt
ucvm_query -f /app/ucvm/conf/ucvm.conf -m ivlsu < test_latlons.txt > test_results.log
</pre>

Users need to change the -m [ivlsu,cvclsu,cvms,cvms5,...etc] to the model abbreviation they want to query.

## More Information
https://github.com/sceccode/ucvm_docker

## Contact
software@scec.org
