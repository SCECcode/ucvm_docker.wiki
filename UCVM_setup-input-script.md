Currently, ucvm has an installation script called: ucvm_setup.py
Typically types to a console, and expects text input responses to questions.
We create a simple API to this script by creating a "response" file which contains the text users would type if interacting with the program.

In the case of this UCVM activity, we input a list of "ucvm" models to build, as text "yes" or "no". The "response" file has no indication what each response means. To intepret, you must compare to the information the script is collecting from users.

In this case, our goal is to create an image for each supported SCEC models. We setup a series of input scripts, each one saying yes to building that one model. We started with cvms. Now we are trying the method with the other models.

This is the current model list for the development branch of UCVM. This now includes WFCVM
User Input List: UCVM v21.7.0 - Model in bold have been confirmed.
<pre>
Enter path or blank to use the default path: /tmp/ucvm
**1. Would you like to install CVM-S4?**
2. Would you like to install COACHELLA?
3. Would you like to install IMPERIAL?
4. Would you like to install CVM-S4.26?
5. Would you like to install CVM-S4.26.M01?
6. Would you like to install CVM-H?
7. Would you like to install CenCalVM?
**8. Would you like to install CCA?**
9. Would you like to install CS173?
10. Would you like to install CS173H?
11. Would you like to install ALBACORE?
12. Would you like to install WFCVM?
</pre>




<pre>
Where would you like UCVM to be installed?
(Default: /home1/maechlin/ucvm-21.7.0)
Enter path or blank to use the default path: 
1 Would you like to install CVM-S4?
2 Would you like to install COACHELLA?
3 Would you like to install IMPERIAL?
4 Would you like to install WFCVM?
5 Would you like to install CVM-S4.26?
6 Would you like to install CVM-H?
7 Would you like to install CCA?
8 Would you like to install ALBACORE?
</pre>

This was the older one: UCVM v19.4
<pre>
Enter path or blank to use the default path: /tmp/ucvm
1. Would you like to install CVM-S4?
2. Would you like to install COACHELLA?
3. Would you like to install IMPERIAL?
4. Would you like to install CVM-S4.26?
5. Would you like to install CVM-S4.26.M01?
6. Would you like to install CVM-H?
7. Would you like to install CenCalVM?
8. Would you like to install CCA?
9. Would you like to install CS173?
10. Would you like to install CS173H?
11. Would you like to install ALBACORE?
</pre>

<pre>
/ucvm/bin
yes
yes
yes
yes
yes
yes
no
no
no
no
yes
<pre>

Indications are now that the script is dynamic, based on which largefiles were retrieved.
<pre>
(base) [maechlin@discovery1 ucvm]$ ./ucvm_setup.py

UCVM 21.7.0 Installation
Copyright (C) 2021 SCEC. All rights reserved.
Using local setup.list and system.list ....
Now check system specific conditions.
System_data - k:  h2ologin
System_data - k:  all
Using local setup.list file

Please answer the following questions to install UCVM.

Note that this install and build process may take up to an hour depending on your
computer speed.
Where would you like UCVM to be installed?
(Default: /home1/maechlin/ucvm-21.7.0)
Enter path or blank to use the default path: 

Would you like to install CVM-S4?
Enter yes or no: yes

Would you like to install COACHELLA?
Enter yes or no: yes

Would you like to install IMPERIAL?
Enter yes or no: yes

Would you like to install WFCVM?
Enter yes or no: yes

Would you like to install CVM-S4.26?
Enter yes or no: yes

Would you like to install CVM-H?
Enter yes or no: yes

Would you like to install CCA?
Enter yes or no: yes

Would you like to install ALBACORE?
Enter yes or no: yes

You have indicated that you would like to install
CVM-S4, COACHELLA, IMPERIAL, WFCVM, CVM-S4.26, CVM-H, CCA, and ALBACORE

You have indicated that you would like to install
Euclid3, Proj4, and FFTW
</pre>
