On the Mac Docker client, there is a dashboard.

To build the bbp image, we ran out of memory during docker build.
To minimize, we modified the setup_inputs.txt to select only the
southern California region (and acceptance tests).

We also raised the max image size to 200Gb.
The resutling image, after first successful build was about 60GB.

