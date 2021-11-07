The UCVM software requires a custom installation process. At one stage, the installation script asks the users which models they want to install. This is the list of models, and their input order.
<pre>
yes (cvm5)
no (cca)
no (cs173)
no (cs173h)
yes (cvms)
yes (cvmsi)
no (cencal)
yes (cvmh)
yes (albacore)
yes (cvlsu)
yes (ivlsu)
yes (wfcvm)
</pre>

<pre>
Would you like to download cvms5, will need 1.2G?
Would you like to download cca, will need 9.2G?
Would you like to download cs173, will need 72G?
Would you like to download cs173h, will need 72G?
Would you like to download cvms, will need 326M?
Would you like to download cvmsi, will need 1.6G?
Would you like to download cencal, will need 21G?
Would you like to download cvmh, will need 1.6G?
Would you like to download albacore, will need 2.3M?
Would you like to download cvlsu, will need 1M?
Would you like to download ivlsu, will need 1M?
Would you like to download wfcvm, will need 50M?
</pre>

One more confirm from current git repo:
<pre>
(base) [maechlin@discovery1 largefiles]$ ./get_large_files.py 
Running in UCVMC/largefiles source directory. 
This script will download and install ucvm.e, ucvm_utah.e and several other files.
Due to the size of the files, this download could take minutes to hours to complete.

Would you like to download cvms5, will need 1.2G?
Enter yes or no: yes

Would you like to download cca, will need 9.2G?
Enter yes or no: yes

Would you like to download cs173, will need 72G?
Enter yes or no: no

Would you like to download cs173h, will need 72G?
Enter yes or no: no

Would you like to download cvms, will need 326M?
Enter yes or no: yes

Would you like to download cvmsi, will need 1.6G?
Enter yes or no: no

Would you like to download cencal, will need 21G?
Enter yes or no: no

Would you like to download cvmh, will need 1.6G?
Enter yes or no: yes

Would you like to download albacore, will need 2.3M?
Enter yes or no: yes

Would you like to download cvlsu, will need 1M?
Enter yes or no: yes

Would you like to download ivlsu, will need 1M?
Enter yes or no: yes

Would you like to download wfcvm, will need 50M?
Enter yes or no: yes
Retrieving files from: http://hypocenter.usc.edu/research/ucvmc/V21_7
Installing files in: /project/scec_608/maechlin/dev/ucvm/largefiles
Retrieving:  proj-5.0.0.tar.gz
Finished downloading:  proj-5.0.0.tar.gz
Retrieving:  fftw-3.3.3.tar.gz
Finished downloading:  fftw-3.3.3.tar.gz
Retrieving:  euclid3-1.3.tar.gz
Finished downloading:  euclid3-1.3.tar.gz
Retrieving:  cvms5.tar.g
</pre>