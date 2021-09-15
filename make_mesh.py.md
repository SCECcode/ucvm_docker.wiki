## make_mesh.py outputs
UCVM Docker images use the make_mesh.py as a test script. When run, it builds a grd.out file that discretizes the western US (this can take 20 minutes). Then make_mesh.py queries all avialable UCVM models using the grd.out grid point file. 

When users runs make_mesh.py it queries 1D models and then each available 3d model. Only the 3D model installed in the UCVM Docker image should succeed. Below is an example of running make_mesh.py in a "cvms5" UCVM Docker image.

<pre>
(base) maechlin@Philip-James-MacBook ucvm_v21_10 % ./start.sh
[ucvm@9739bbba4799 target]$ cp ../make_mesh.py .
[ucvm@9739bbba4799 target]$ ./make_mesh.py
ucvm_query -f /app/ucvm/conf/ucvm.conf -m bbp1d < out.grd > mesh_bbp1d.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model bbp1d : 48 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m 1d < out.grd > mesh_1d.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model 1d : 40 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvms < out.grd > mesh_cvms.out
Model cvms is not a valid model. It was not enabled when UCVM was compiled or the config key cvms_modelpath is not defined.
Failed to add parsed model cvms
Failed to enable model list cvms
Mesh extraction for model cvms : 0 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvms5 < out.grd > mesh_cvms5.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvms5 : 102 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvmsi < out.grd > mesh_cvmsi.out
Model cvmsi is not a valid model. It was not enabled when UCVM was compiled or the config key cvmsi_modelpath is not defined.
Failed to add parsed model cvmsi
Failed to enable model list cvmsi
Mesh extraction for model cvmsi : 0 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvmh < out.grd > mesh_cvmh.out
Model cvmh is not a valid model. It was not enabled when UCVM was compiled or the config key cvmh_modelpath is not defined.
Failed to add parsed model cvmh
Failed to enable model list cvmh
Mesh extraction for model cvmh : 0 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m albacore < out.grd > mesh_albacore.out
Model albacore is not a valid model. It was not enabled when UCVM was compiled or the config key albacore_modelpath is not defined.
Failed to add parsed model albacore
Failed to enable model list albacore
Mesh extraction for model albacore : 0 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m cca < out.grd > mesh_cca.out
Model cca is not a valid model. It was not enabled when UCVM was compiled or the config key cca_modelpath is not defined.
Failed to add parsed model cca
Failed to enable model list cca
Mesh extraction for model cca : 0 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m ivlsu < out.grd > mesh_ivlsu.out
Model ivlsu is not a valid model. It was not enabled when UCVM was compiled or the config key ivlsu_modelpath is not defined.
Failed to add parsed model ivlsu
Failed to enable model list ivlsu
Mesh extraction for model ivlsu : 0 seconds
/app/ucvm/bin/ucvm_query -f /app/ucvm/conf/ucvm.conf -m cvlsu < out.grd > mesh_cvlsu.out
Model cvlsu is not a valid model. It was not enabled when UCVM was compiled or the config key cvlsu_modelpath is not defined.
Failed to add parsed model cvlsu
Failed to enable model list cvlsu
Mesh extraction for model cvlsu : 0 seconds
</pre>