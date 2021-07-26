This is needed in order to run the Linux version of the Aspire Link checker

First, you need to download the 64 bit Java runtime from:
[https://java.com/en/download/linux_manual.jsp](https://java.com/en/download/linux_manual.jsp)

[_I then moved the file c:/temp, but you can use whatever working directory you like_].

To install the Java runtime, following the Linux installation instructions at:
[https://java.com/en/download/help/linux_x64_install.html](https://java.com/en/download/help/linux_x64_install.html)

[_In the code that follows `/home/alfi1 `is my home directory_]

`mv /mnt/c/temp/jre-8u291-linux-x64.tar.gz .`

`cd /usr`

`sudo mkdir java`

`sudo mv /home/alfi1/jre*gz .`

`sudo tar zxvf jre-8u291-linux-x64.tar.gz`

`sudo rm *gz`

Then, download the JDBC Redshift driver. I used the instructions and download link at:
[https://dwgeek.com/connect-redshift-using-python-and-jdbc-driver-example.html](https://dwgeek.com/connect-redshift-using-python-and-jdbc-driver-example.html)

The file you need is **redshift-jdbc42-2.0.0.4.jar**

Move the driver to a place of your choice, and tell Linux where to find it:

`mv /mnt/c/temp/redshift-jdbc42-2.0.0.4.jar .`

`export CLASSPATH=/home/alfi1/redshift-jdbc42-2.0.0.4.jar`

`export JAVA_HOME=/usr/java/jre1.8.0_291`

Download the Python module you will need to connect to Advanced MIS using the JDBC driver:

`pip install jaydebeapi`

In order for the script to run with each new session, two environment variables need adding to Linux:

`sudo vi .profile`

Add two lines to the bottom:

`export CLASSPATH=/home/alfi1/redshift-jdbc42-2.0.0.4.jar`

`export JAVA_HOME=/usr/java/jre1.8.0_291`
