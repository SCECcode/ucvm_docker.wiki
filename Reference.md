## Contents of Repo - UCVM Docker Versions
Each subdirectory in this UCVM repo contains a slightly different dockerized version of UCVM. As a result, the Dockerfiles used to construct the images are somewhat different. We recommend using only the most recent Docker images, created using scripts in ucvm_v21_10
## ucvm_v21_10
This is the most recent version of ucvm. It includes the base ucvm, plus one model per image. These images have been pushed to dockerhub and they are the preferred dockerized version. They do not include the python plotting libraries.
## miniucvm
This was the first containerized version of UCVM created by the group. It showed proof of concept and a working Dockerfile
## py3ucvm
This is the python3 version of ucvm in a docker container.

## Current UCVM Docker Images on Dockerhub
1. sceccode/ucvm_1210_cencal:09131731   (9.04GB)
2. sceccode/ucvm_1210_wfcvm:09131731   (6.44GB)
3. sceccode/ucvm_1210_albacore:09131731   (6.27GB)
4. sceccode/ucvm_1210_cca:09131731   (19.7GB)
5. sceccode/ucvm_1210_cvlsu:09131731   (6.27GB)
6. sceccode/ucvm_1210_ivlsu:09131731   (6.27GB)
7. sceccode/ucvm_1210_cvms:09131731   (6.27GB)
8. sceccode/ucvm_1210_cvmh:09131731   (9.94GB)
9. sceccode/ucvm_1210_cvmsi:09131731   (7.32GB)
10. sceccode/ucvm_1210_cvms5:09131731   (9.63G)


## Docker Client Software - Download
Docker is an open-source platform to build, ship, and run applications, whether on laptops, data center virtual machines, or the cloud with OS-level virtualization. 
- The official <a href="http://docs.docker.com">Docker documentation</a> 
- The <a href="https://docs.docker.com/engine/reference/commandline/images/">Docker images</a> to setup your docker installation and step through the quickstart guide.