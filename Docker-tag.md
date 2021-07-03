## Commit local docker to dockerhub
Begin by giving local images tag names:
<pre>
(base) maechlin@Philip-James-MacBook mydocker % docker images
REPOSITORY      TAG        IMAGE ID       CREATED       SIZE
ucvm_wfcvm      07021555   bc26446c9684   4 hours ago   4.59GB
ucvm_albacore   07021555   9a23c0a2253c   5 hours ago   4.42GB
ucvm_cca        07021555   49ef146b410b   5 hours ago   17.8GB
ucvm_cvlsu      07021555   c2e258787455   5 hours ago   4.42GB
ucvm_ivlsu      07021555   b87f75d2a284   5 hours ago   4.42GB
ucvm_cvms       07021555   82014646db4d   5 hours ago   6.29GB
ucvm_cvmh       07021555   23a7acc5c02f   5 hours ago   8.09GB
ucvm_cvmsi      07021555   13b617bc0030   5 hours ago   8.72GB
ucvm_cvms5      07021555   c512877403ed   5 hours ago   7.78GB
(base) maechlin@Philip-James-MacBook mydocker % pwd   
/Users/maechlin/mydocker
(base) maechlin@Philip-James-MacBook mydocker % docker tag ucvm_wfcvm sceccode/ucvm_wfcvm
Error response from daemon: No such image: ucvm_wfcvm:latest
(base) maechlin@Philip-James-MacBook mydocker % docker tag ucvm_wfcvm sceccode/ucvm_wfcvm:07021555
Error response from daemon: No such image: ucvm_wfcvm:latest
(base) maechlin@Philip-James-MacBook mydocker % docker tag ucvm_wfcvm:07021555 sceccode/ucvm_wfcvm:07021555
</pre>

Once the tag command works: