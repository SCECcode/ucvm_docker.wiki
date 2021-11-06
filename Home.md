## UCVM Docker Overview
SCEC's [UCVM Software](http://github.com/SCECcode/ucvm) is scientific software used to query seismic velocity models for California and other regions. UCVM is designed to be compiled and run on Linux computers. UCVM involves C, C++, FORTRAN, and python software and uses open-source Linux operating systems and compilers. 

## ucvm_docker
This ucvm_docker repo contains scripts for running UCVM Docker Images and scripts for creating (building) UCVM Docker Images. The information about building UCVM docker images is not needed by most users.

## Motivation for UCVM Docker Images
Geoscientists interested in crustal seismic velocity information may use SCEC UCVM software as a standard method for querying the models. Here we prototype Docker-based distributions of UCVM and SCEC seismic velocity models. Scientists interested in querying any of 10 U.S. seismic velocity models can retrieve UCVM Docker images that include the model data, and query the model using the ucvm interface.

Compiling the UCVM distribution can be a challenge for researchers. SCEC is using Docker virtualization technology to simplify access to UCVM. By using Docker on their Linux, Mac, or PC, computer, users can run a pre-built version of UCVM easily.

## Ways to Access UCVM Velocity Models
Users have serveral options for accessing the UCVM software:

1. [SCEC Community Model Viewer (preliminary version)](http://moho.scec.org/UCVM_web/web/viewer.php)
* No UCVM software installation required.
2. Run UCVM Docker Images in a container on thier local computer
* Users must install a free [Docker](https://docker.com) Docker software client on their computers. Then UCVM runs on the users computer.
3. UCVM is used to build large simulation meshes for ground motion simulations. 
* The UCVM has parallel extensions that use MPI to signicantly speed-up the extraction of material properties from California velocity models by using parallel extractions. To build and run UCVM on Linux clusters, users can retrieve [UCVM souce code](https://github.com/sceccode/ucvm.git) from Github and compile it on a Linux-type system using GNU compilers. 

## Considerations before using UCVM Docker Images
* UCVM users may find the [UCVM Webviewer](http://moho.scec.org/UCVM_web/web/viewer.php) easier to use than UCVM Docker images. However, researcher may want to use UCVM Docker images their extract material properties from UCVM models for 100-1M data points. Queries below 100 pts might be easier using the website. Points more then 1M may require native installation of UCVM on a Linux server. 

## Required Computer Capabilities for using UCVM Images
Using UCVM Docker images to run UCVM requires basic command line computing skills from users. Users should be comfortable moving around (cd, ls, pwd) at a Linux bash shell. UCVM Docker image users also need to run UCVM command line interfaces with appropriate parameters, like [ucvm_query]() and [basin_query]().

## Overview of Running an UCVM Image
* User installs [Docker](https://docker.com) client software on their computer (Mac,Windows,Linux)
* User creates an Dockerhub [Dockerhub](https://hub.docker.com/) user account
* User starts the Docker client on their local computer
* User open a terminal window on their local computer
* User creates a "target" directory where files will be saved after container exits:
<pre>
$ mkdir target
</pre>
* User runs the UCVM Docker image for "cvms5". This abbreviation maps to model named" CVM-S4.26"
<pre>
$ docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  sceccode/ucvm_1210_cvms5:09131139
</pre>

Docker will then look on your local system for the specific image "sceccode/ucvm_1210_cvms5:09131139" and it will look on Dockerhub and retrieve it from there when the image is not found locally.

## Example UCVM Image Use Case
The Docker images contain a two part test program. Using a user on a Mac, with Docker installed and running, here's how to run the UCVM Docker image.
* User moves to ucvm_docker directory on their Laptop
* mkdir /Users/maechlin/ucvm_docker
* cd /Users/maechlin/ucvm_docker
* User creates "target" directory for exchanging files with the UCVM Container
* cd /Users/maechlin/ucvm_docker
* mkdir target
* ls /Users/maechlin/ucvm_docker/target
* start Image (see above)
* At the command line prompt at: /app/target
<pre>
cp ../make_mesh.py
</pre>
* Run make_mesh.py
<pre>
./make_mesh.py
</pre>
This will run a script that creates a 300K input data file called "grd.out" and writes it to the "target" directory. Then the make_mesh.py script uses that file to query each SCEC velocity models. Only queries for the "selected" CVM (in this case "cvms5") will succeed in this script. However the script provides a good example of how the UCVM Images can be used to extract properties for a moderate number of points.

## Contact
software@scec.org