Currently, ucvm has an installation script called: ucvm_setup.py
Typically types to a console, and expects text input responses to questions.
We create a simple API to this script by creating a "response" file which contains the text users would type if interacting with the program.

In the case of this UCVM activity, we input a list of "ucvm" models to build, as text "yes" or "no". The "response" file has no indication what each response means. To intepret, you must compare to the information the script is collecting from users.

In this case, our goal is to create an image for each supported SCEC models. We setup a series of input scripts, each one saying yes to building that one model. We started with cvms. Now we are trying the method with the other models.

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

The Questions are:
<pre>
Enter path or blank to use the default path: /tmp/ucvm
Would you like to install CVM-S4?
Would you like to install COACHELLA?
Would you like to install IMPERIAL?
Would you like to install CVM-S4.26?
Would you like to install CVM-S4.26.M01?
Would you like to install CVM-H?
Would you like to install CenCalVM?
Would you like to install CCA?
Would you like to install CS173?
Would you like to install CS173H?
Would you like to install ALBACORE?
</pre>