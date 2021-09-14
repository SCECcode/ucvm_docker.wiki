## Potential Benefits to Research using UCVM Docker Images
- Full UCVM software installation is not needed. Downloading UCVM Docker images is simple.
- UCVM software is now portable to previously unsupported operating systems including Mac and Windows.
- Docker images with individual models require less disk space on users computers. Users can retreieve, usem remove images easily.

## Potential Limitations
- Users must be comfortable running ucvm from a command line interface. This over means they are creating output files, and extracting selected information for plotting.
- Users must work within limits of images and local computers. There are some ucvm problems, such as creating simulation meshes, that won't run on laptops. So users need to understand large-scale usage will probably require installation of UCVM on Linux systems with MPI.
- UCVM is used on supercomputers, for example, to build simulation meshes. The docker version of UCVM may not work for this purpose. There may be a query limit on number of inputs points that an image can query.