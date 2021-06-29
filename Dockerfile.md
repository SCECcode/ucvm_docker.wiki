(base) maechlin@Philip-James-MacBook mydocker % cat Dockerfile
<pre>
# Create UCVM model docker image
FROM amazonlinux
RUN yum -y install autoconf automake autotools-dev libtool
RUN yum -y install make git
RUN yum -y install gcc
RUN yum -y install gcc-c++
RUN yum -y install gcc-gfortran
RUN yum -y install python3
WORKDIR /ucvm
COPY ucvm/ ./src
WORKDIR /ucvm/src/largefiles
COPY get_largefile_inputs.txt ./get_largefile_inputs.txt
RUN ./get_large_files.py < ./get_largefile_inputs.txt
RUN ./stage_large_files.py
WORKDIR /ucvm/src
COPY setup_inputs.txt ./setup_inputs.txt
RUN ./ucvm_setup.py < ./setup_inputs.txt
WORKDIR /ucvm
CMD /bin/bash -c 'source /ucvm/bin/conf/ucvm_env.sh'
</pre>