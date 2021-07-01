## This Dockerfile initial conditions are:
The ucvm git repo target branch has been git cloned into the current directory, called ucvm.
The ucvm_plotting git repo main branch has been git cloned into current directory, called ucvm_plotting.
We used git clone commands that only retrieves files for a single branch, to save space.
Also, in the ucvm subdirectory, I ran the ./get_large_files.py script and asked to save the southern California SCEC models including:
cvms,cvmsh,cvms5,cvmsi,alabore,ivlsu,cvlsu

## Then, the Dockerfile gives instructions to:
Start with a vanilla amazonlinux image.

## Set UCVM paths in the image:
Assume that ucvm gets installed into: /app/bin
So: /app/bin/bin/ucvm_query should be a valid path to ucvm_query in the image.

The expectation is that users will start the model and mount a target directory, and the target directory will be the input and output point for files, to and from the image:

* On the users computer:
/Users/maechlin/mydocker/target

* In the image, this directory gets mounted here:
/app/target

## Docker start container command, that mounts the input output directory
docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target ucvm:Thur1345

## Dockerfile
(base) maechlin@Philip-James-MacBook mydocker % cat Dockerfile
<pre>
# Create UCVM model docker image
FROM amazonlinux
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8
#
# Setup path for installation of ucvm into /app/bin
#
ENV UCVM_SRC_PATH=/app/src UCVM_INSTALL_PATH=/app/bin LD_LIBRARY_PATH=/app/bin/lib/euclid3/lib:/app/bin/lib/proj-5/lib:/app/bin/model/cvms/lib:/app/bin/model/cvms5/lib:/app/bin/model/cvmh1511/lib
ENV PYTHONPATH=/app/bin/utilities/pycvm
ENV PATH="/app/bin/bin:${PATH}"
#
RUN yum install -y make autoconf automake autotools-dev libtool gzip bzip2 gcc gcc-gfortran gcc-c++ which python2 pip basemap
#
WORKDIR /app
COPY ucvm/ ./src
# Install largefiles
WORKDIR /app/src/largefiles
RUN ./stage_large_files.py
WORKDIR /app/src
COPY setup_inputs.txt ./setup_inputs.txt
RUN ./ucvm_setup.py < setup_inputs.txt
#
# Remove the src directories to save space
#
WORKDIR /app
RUN rm -rf src
#
# Define file input/output mounted disk
#
VOLUME /app/target
#
# Setup user with test input files
#
WORKDIR /app/target
COPY test_latlons.txt ./test_latlons.txt
#
#
# Load the ucvm_plotting library
#
#WORKDIR /app/src
#COPY ucvm_plotting ./plotting
#WORKDIR /app/src/plotting
#RUN pip install matplotlib
#RUN pip install --user git+https://github.com/matplotlib/basemap.git
#RUN ./unpack-dist
#
# start as command line terminal
#
CMD ["/bin/bash"]
</pre>