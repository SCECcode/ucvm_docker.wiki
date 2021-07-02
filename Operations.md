## Initial Conditions:
The users wants to query one, or more, SCEC CVMs using ucvm on their laptop.
Their might want their output information formats to include: points, profiles, surfaces
The users may have input list of lat,lon points to query, and want the results output.
The user may want an interface to collect their query points, then perform the query, then return the output data files.
The users many have "mesh" specifications they'd like to use and generate a mesh in a particular format.

## On the Users Computer:
Start the Docker Server. Preference is for image sizes of 50GB or larger.

## On the Users Computuer:
Select a <target> directory. Your <target> directory will be a location on your computer where you put your ucvm_query input files (list of points, plot specifications, mesh description) and this is where your output results (list of points, vertical profile, cross section, map view) will be written.

## From my home directory:
$pwd
/Users/maechlin

## Create the <target> directory
$mkdir target

## Then, determine the path for this directory:
$ls
/Users/maechlin/target

## Then, run the docker image and mount this directory to the container volume:
docker run --rm -it --mount type=bind,source="$(pwd)"/target,destination=/app/target  ucvm:Thur1345