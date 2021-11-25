* [Running UCVM Docker Images - Quickstart](#Running-UCVM-Docker-Images---Quickstart)
* [Determine Model in Image](#Determine-Models-in-image)
* [Basic UCVM Queries](#Basic-UCVM-queries)
* [Building Docker Images](#building-docker-images)

## Running UCVM Docker Images - Quickstart
UCVM Docker images contains UCVM software which can be run without a significant installation process. Users install the Docker client on their Laptops, and then use the Docker client software to run UCVM Docker images. Docker client software is available as a free software download for several operating systems including MacOS, Windows, and Linux.

1. Install Docker Client on User Computer and Start Docker Client
- Docker Client download from [Dockerhub](https://hub.docker.com)
- Increase Docker configuration to 2 CPUs and 50GB memory

2. Open a terminal window on your local computer, and create a directory where you will run UCVM.
- mkdir /Users/maechlin/ucvm_docker
- cd /Users/maechlin/ucvm_docker

3. Create a "target" directory where UCVM files are input/output
- cd /Users/maechlin/ucvm_docker
- mkdir target
- ls /Users/maechlin/ucvm_docker/target

4. Open a terminal window and start the UCVM Docker image using the docker run command below. The UCVM image will be downloaded from Dockerhub. The image is about 6GB so download time may be minutes or longer.
- docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  ucvm_1210_cvms5:09131731

5. The images starts and users sees a Linux bash shell command line prompt as user "ucvm" in directory: /app/target
 
7. Run a ucvm_query test query
- $ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvmh < /app/test_latlons.txt

8. Create your own test_latlons.txt in your "target" directory
- Files saved to "target" will be saved after container exits. So put any input or outputs in the "target" directory. 
- If you edit the /app/ucvm/conf/ucvm.conf file, since that file is in the container file system, file edits will be lost when the container exits.

## Determine-Models-in-Image
When UCVM Docker images are created, only selected velocity models are installed. This keeps the size of Docker images lower. As a result, UCVM Docker image users may want to know which velocity models are installed in their local system. The UCVM executable program, called ucvm_query, can be used to determine which velocity models are installed, as in this following example.
<pre>
$ ucvm_query -H
</pre>
returns
<pre>
(base) [maechlin@discovery1 ~]$ ucvm_query -H
Usage: ucvm_query [-m models<:ifunc>] [-p user_map] [-c coordtype] [-f config] [-z zmin,zmax] [-b] < file.in

Flags:
	-h This help message.
	-H Detail help message.
	-m Comma delimited list of crustal/GTL models to query in order
	   of preference. GTL models may optionally be suffixed with ':ifunc'
	   to specify interpolation function.
	-c Z coordinate mode: geo-depth (gd, default), geo-elev (ge).
	-f Configuration file. Default is ./ucvm.conf.
	-p User-defined map to use for elevation and vs30 data.
	-v Display model version information only.
	-z Optional depth range for gtl/crust interpolation.

	-b Optional output in json format

	-l Optional input lon,lat,Z(depth/elevation)

Input format is:
	lon lat Z

Output format is:
	lon lat Z surf vs30 crustal cr_vp cr_vs cr_rho gtl gtl_vp gtl_vs gtl_rho cmb_algo cmb_vp cmb_vs cmb_rho

Notes:
	- If running interactively, type Cntl-D to end input coord list.

Version: 21.7.0

Installed Resources:
          1d : crustal model
       bbp1d : crustal model
    cmuetree : crustal model
       1dgtl : gtl
      elygtl : gtl
       cvms5 : crustal model
         cca : crustal model
       cs173 : crustal model
      cs173h : crustal model
      linear : ifunc
         ely : ifunc
        ucvm : map
        yong : map
 model_etree : model i/f
 model_patch : model i/f
   map_etree : map i/f
</pre>

## Basic UCVM Queries
'ucvm_query' is the basic UCVM interface that queries velocity model of interest.

<pre>
$ ucvm_query -f /usr/local/opt/ucvm/conf/ucvm.conf -m cvmh -l 33.84007,-117.95683,0.0
</pre>
returns
<pre>
 -117.9568    33.8401      0.000     34.438    293.500       cvmh   1238.170    120.690   1450.659       none      0.000      0.000      0.000      crust   1238.170    120.690   1450.65
</pre>

The results are in a column oriented format. Abbreviations are like this:
<pre>
Output format is:
   0   1  2  3    4     5       6     7     8     9   10      11    12       13     14      15     16
  lon lat Z surf vs30 crustal cr_vp cr_vs cr_rho gtl gtl_vp gtl_vs gtl_rho cmb_algo cmb_vp cmb_vs cmb_rho
</pre>

The first three colums are the input values of lon (decimal degrees), lat (decimal degrees), and depth (meters). The other columns that are returned are information about the velocity model used provide the material properties. Crustal models, and Geotechnical Models can be stored and used seperately in UCVM. The contributions of each model are shown in columns 5-8 and 10-12, but the combined results returned in 14-16 are typically used by modelers.
<pre>
 -118.0000    34.0000      0.000    280.896    390.000      cvmsi    696.491    213.000   1974.976       none      0.000      0.000      0.000      crust    696.491    213.000   1974.976
 -118.0000    34.0000     50.000    280.896    390.000      cvmsi   1669.540    548.000   2128.620       none      0.000      0.000      0.000      crust   1669.540    548.000   2128.620
 -118.0000    34.0000    100.000    280.896    390.000      cvmsi   1683.174    603.470   2130.773       none      0.000      0.000      0.000      crust   1683.174    603.470   2130.773
 -118.0000    34.0000    500.000    280.896    390.000      cvmsi   2701.217   1475.609   2354.105       none      0.000      0.000      0.000      crust   2701.217   1475.609   2354.105
 -118.0000    34.0000   1000.000    280.896    390.000      cvmsi   3330.909   1945.594   2443.042       none      0.000      0.000      0.000      crust   3330.909   1945.594   2443.042
</pre>

## Building-Docker-Images
Basic steps
1. create a build docker images directory
2. git clone ucvm
3. cd ucvm/largefiles and run get_large_files. Large files will be pulled from here into the ./src directory in the image. This can be removed after all images are built
4. git clone ucvm_docker
5. cd into ucvm_docker/ucvm_v21_10
6. git clone ucvm - this provides the src that will be copied into the image. Scripts will move the required large file in use. This ucvm directory can be removed after the images are built, and should not be added to the ucvm_docker repo.
7. The Dockerfile and build process, for single images, makes use of a "feature" of the ucvm installation scripts, in which is only stages files that it finds in the largefiles directory. This is why the get_largefiles, lists many images, but the stagelarge files only stages one.
8. Move the non-model large files into the ucvm_v21_10/ucvm/largefiles subdirectory.
<pre>
-rw-r--r--   1 maechlin  staff        1254 Nov  7 12:45 README
-rwxr-xr-x   1 maechlin  staff        5101 Nov  7 12:45 check_largefiles_md5.py
-rw-r--r--   1 maechlin  staff      117191 Nov  7 13:45 euclid3-1.3.tar.gz
-rw-r--r--   1 maechlin  staff     4001836 Nov  7 13:45 fftw-3.3.3.tar.gz
-rwxr-xr-x   1 maechlin  staff        8389 Nov  7 12:45 get_largefiles.py
-rw-r--r--   1 maechlin  staff     1076823 Nov  7 13:45 proj-5.0.0.tar.gz
-rwxr-xr-x   1 maechlin  staff        6199 Nov  7 13:06 stage_largefiles.py
-rw-r--r--   1 maechlin  staff   611953947 Nov  7 13:45 test-grid-lib-1d.ref
-rw-r--r--   1 maechlin  staff  1227960585 Nov  7 13:44 ucvm.e
-rw-r--r--   1 maechlin  staff   439009516 Nov  7 13:44 ucvm_utah.e
</pre>
