## Dockerfile for UCVM
Properly configured, we can use the Dockerfile development work by our SCEC group. We need to merge our git repos. 

We want to build a docker image that will run in a docker container. UCVM has a complex make process, that tries to  build codes on linux with gcc compilers, based on configure, autoconf, and automake.


## Distribution Format
To help avoid large Docker images, we put one CVM into each image. The idea (for now) is that you can get as many of the images as you like.

We have a single Dockerfile we use to create image.
The only change is the input response to the ./ucvm_setup.py < setup_inputs.py

This files has text lines that say yes or no. Each yes/no response in this setup_inputs.txt file represents user inputs. At this point, we are only putting one model in each image, so there is only one "yes" for any of these input setup_input files.

## 