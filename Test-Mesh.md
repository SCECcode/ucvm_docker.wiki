## Example Use Case

The Docker images contain a two part test program. Using a user on a Mac, with Docker installed and running, here's how to run the UCVM Docker image.

* User moves to ucvm_docker directory on their Laptop cd /Users/maechlin/ucvm_docker
* User reviews is currently in "target" directory, the file exchange directory between Laptop and Container.
** pwd
/Users/maechlin/ucvm_docker/
** ls target

* User starts UCVM Docker image that will 
** ./start.sh

The UCVM Linux shells starts, and the User is placed at a command line prompt in a directory called: /app/target
<pre>
[ucvm@65b00f2cf0e2 target]$ pwd
/app/target
[ucvm@65b00f2cf0e2 target]$ ls
[ucvm@65b00f2cf0e2 target]$
</pre>

Copy a script from the container to target directory.
* cp /app/make_mesh.py .

The run the script to generate an input mesh for ucvm:
* ./make_mesh.py

This will generate a 100,000 mesh point input file in your target directory. This is a moderate query for ucvm. Now query the available model this way.
<pre>
./ucvm_query -f /app/ucvm/conf/ucvm/conf -m cencal < grd.in > grd.out
</pre>

This will run and output a grd.out file that has all the colums from grd.in and it add 3 new columns vp, vs, and rho for the given point.