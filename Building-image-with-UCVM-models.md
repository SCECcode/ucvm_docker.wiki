The material below was printed after I started the docker daemon on my computer, then issued a docker command.

<pre>
(base) maechlin@Philip-James-MacBook mydocker % docker build --rm -t ucvm:06291139 .
[+] Building 1553.1s (22/22) FINISHED                                                                                               
 => [internal] load build definition from Dockerfile                                                                           0.0s
 => => transferring dockerfile: 37B                                                                                            0.0s
 => [internal] load .dockerignore                                                                                              0.0s
 => => transferring context: 34B                                                                                               0.0s
 => [internal] load metadata for docker.io/library/amazonlinux:latest                                                          8.8s
 => [auth] library/amazonlinux:pull token for registry-1.docker.io                                                             0.0s
 => [internal] load build context                                                                                              0.1s
 => => transferring context: 40.16kB                                                                                           0.1s
 => [ 1/16] FROM docker.io/library/amazonlinux@sha256:2e42b5d170dbb6d54d35b3b64627480de9687b52cfbab2086267a0fd2acd7bef         0.0s
 => CACHED [ 2/16] RUN yum -y install autoconf automake autotools-dev libtool                                                  0.0s
 => CACHED [ 3/16] RUN yum -y install make git                                                                                 0.0s
 => CACHED [ 4/16] RUN yum -y install gcc                                                                                      0.0s
 => CACHED [ 5/16] RUN yum -y install gcc-c++                                                                                  0.0s
 => CACHED [ 6/16] RUN yum -y install gcc-gfortran                                                                             0.0s
 => CACHED [ 7/16] RUN yum -y install python3                                                                                  0.0s
 => CACHED [ 8/16] WORKDIR /ucvm                                                                                               0.0s
 => CACHED [ 9/16] COPY ucvm/ ./src                                                                                            0.0s
 => CACHED [10/16] WORKDIR /ucvm/src/largefiles                                                                                0.0s
 => CACHED [11/16] COPY install_inputs.txt ./install_inputs.txt                                                                0.0s
 => [12/16] RUN ./get_large_files.py < ./install_inputs.txt                                                                  845.1s
 => [13/16] RUN ./stage_large_files.py                                                                                         0.8s 
 => [14/16] WORKDIR /ucvm/src                                                                                                  0.0s 
 => [15/16] COPY setup_inputs.txt ./setup_inputs.txt                                                                           0.0s 
 => [16/16] RUN ./ucvm_setup.py < ./setup_inputs.txt                                                                         445.7s 
 => exporting to image                                                                                                       252.3s 
 => => exporting layers                                                                                                      252.3s 
 => => writing image sha256:6c156c689539c6a20525796a5b82a310707aed24c51b317c2c4c6c9be0691636                                   0.0s 
 => => naming to docker.io/library/ucvm:06291139                                                                               0.0s 
                                                                                                                                    
Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them                                
(base) maechlin@Philip-James-MacBook mydocker % docker build --rm -t ucvm:06291139 .
</pre>