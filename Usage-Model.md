## UCVM Docker Image Usage Model
The UCVM Docker image gives usages a command line access to the program: ucvm_query
- Inputs:
-- List of lat/lon/depth values
-- Path to configuration file
-- Model abbreviation
- Outputs:
-- List of lat/lon/depth values with vp, vs, density from model added for each point





## .dockerignore file
There is a .dockerignore file that defines which files not to include in the image. The Dockerfile and this README.md are excluded.

## Build Docker images for CVMs registered into UCVM
The top level script is: build_all.sh which invokes docker build 9 times, one for each model that we distribution in a docker image.
This script moves the model .gz file into the largefiles directory, then runs the build.

## Dockerfile
This lists the steps needed to build the container. It starts with a amazonlinux base image, add compilers and python.

It copies the ucvm git repo from the build computer into the image, and then invokes the build process. The build process runs, installs results in a directory: /app/ucvm

As the docker build concludes, the Dockerfile commands removed the source files, leaving only the binary files and the model files for the selected model.

## Docker Software