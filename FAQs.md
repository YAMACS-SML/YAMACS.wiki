Welcome to the FAQs! We will update this page with any problems users may encounter using our plugins.

**I am getting a _missing package_ error in Python. What should I do?**

Users need to check the Python interpreter version to solve the NumPy missing package issue (and other similar issues related to missing packages). Please note that to work, the package installer (pip) requires **Python 3.7** or later.

1. Identify the correct path of the Python interpreter used by YASARA; this can be done by adding the following instructions to the plugins: 
`import sys; print(sys.executable);`.
The path of the Python interpreter used by YASARA will be printed in YASARA console (e.g., C:\pyhton33\yasaraw.exe).
2. Make sure that the Python interpreter version used by YASASA **is greater or equal to 3.7**.
To check the interpreter version, the user can run the following command in a terminal window:
`c:\python33\python -v`.
If the python version is greater or equal to 3.7, the user can continue with steps 3 and 4. 
If the python version is lower than 3.7, the user must switch to Python 3.7 (see **How to force version switch** paragraph below).
3. Go to python path (e.g., C:\python33\) by using CMD (Windows) or a shell window (Linux)
4. Run the following command to install the missing package:
`python -m pip install numpy`.
Change **numpy** with the name of the missing package, if different.


**_How to force version switch_**

Users can force the switch from Python 3.3 (or from the default Python interpreter used by YASARA) to Python 3.7:
* by installing the latter into a different folder (e.g., C:\python37), OR
* by renaming the default directory (e.g., C:\python33 renamed in C:\python33.backup), OR
* by changing the correct version directory to the previous default directory name (e.g., C:\python37 renamed in C:\python33). 

After that, users can continue with steps 3 and 4.
