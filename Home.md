## UCVM Docker Overview
SCEC's [UCVM Software](http://github.com/SCECcode/ucvm) is scientific software used to query seismic velocity models for California and other regions. UCVM is designed to be compiled and run on Linux computers. UCVM involves C, C++, FORTRAN, and python software and uses open-source Linux operating systems and compilers. 

This ucvm_docker repo contains scripts for running UCVM Docker Images. The scripts for creating (building) UCVM Docker Images and information about building UCVM docker images is not needed by most users. Those scripts are located in a separate github repository called [create_ucvm_docker](https://github.com/SCECcode/create_ucvm_docker).

## Benefit using UCVM Docker Images
Geoscientists interested in crustal seismic velocity information may use SCEC UCVM software as a standard method for querying the models. 

Compiling the UCVM distribution can be a challenge for researchers. SCEC is using Docker virtualization technology to simplify access to UCVM. By using Docker on their Linux, Mac, or PC, computer, users can run a pre-built version of UCVM easily.

Here we provide Docker-based distributions of UCVM and SCEC seismic velocity models. Scientists interested in querying any of 10 U.S. seismic velocity models can retrieve UCVM Docker images that include the model data, and query the model using the ucvm interface.

## Ways to Access UCVM Velocity Models
Users have serveral options for accessing the UCVM software:

1. [SCEC Community Model Viewer (preliminary version)](http://moho.scec.org/UCVM_web/web/viewer.php)
* No UCVM software installation required.
2. Run UCVM Docker Images in a container on thier local computer
* Users must install a free [Docker](https://docker.com) Docker software client on their computers. Then UCVM runs on the users computer.
3. UCVM is used to build large simulation meshes for ground motion simulations. 
* The UCVM has parallel extensions that use MPI to signicantly speed-up the extraction of material properties from California velocity models by using parallel extractions. To build and run UCVM on Linux clusters, users can retrieve [UCVM souce code](https://github.com/sceccode/ucvm.git) from Github and compile it on a Linux-type system using GNU compilers. 

## Considerations before using UCVM Docker Images
UCVM users may find the [UCVM Webviewer](http://moho.scec.org/UCVM_web/web/viewer.php) easier to use than UCVM Docker images. However, researcher may want to use UCVM Docker images their extract material properties from UCVM models for 100-1M data points. Queries below 100 pts might be easier using the website. Points more then 1M may require native installation of UCVM on a Linux server. 

## Required Computer Capabilities for using UCVM Images
Using UCVM Docker images to run UCVM requires basic command line computing skills from users. Users should be comfortable moving around (cd, ls, pwd) at a Linux bash shell. UCVM Docker image users also need to run UCVM command line interfaces with appropriate parameters, like [ucvm_query]() and [basin_query]().